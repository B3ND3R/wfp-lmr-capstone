# Tutorial 3: Inference Pipeline

This tutorial explains how the platform turns stored satellite data into livestock mortality risk predictions — the feature engineering, model ensemble, and output formats.

---

## Overview

```
S3: parquets/{dataset}/*.parquet
        │
        ▼  lmr --mode feature-extract
        │
S3: inference/ward_features_.../ward_features_{scheme}.parquet
        │
        ▼  lmr --mode infer --scheme biannual|quadseasonal|monthly
        │
S3: predictions/livestock-mortality/{date}/ward_predictions.{csv,geojson,tif}
```

The inference code lives in [`backend/src/lmr/infer/`](../../backend/src/lmr/infer/).

---

## Step 1: Feature extraction

**Code:** [`backend/src/lmr/infer/ward_features.py`](../../backend/src/lmr/infer/ward_features.py) (~1000 lines)

This is the most complex part of the pipeline. It reads all the wide-format parquets from S3 and engineers the features the trained models expect.

### What features are computed?

Starting from raw satellite values (NDVI, LST, reflectance, rainfall, soil moisture), the pipeline computes:

**Temporal lags** — values from 1, 2, and 3 months prior. Example: `ndvi_250m_lag2` is NDVI from 2 months ago. These let the model see whether vegetation is improving or declining.

**Rolling means** — averages over the past 2, 3, or 6 months. Example: `ppt_roll3_mean` is mean monthly rainfall over the past 3 months. Smooths out noise.

**Anomalies** — deviation from the long-term calendar-month mean. Example: `ndvi_anom` is current NDVI minus the average NDVI for that calendar month, computed over all available history. This tells you whether this month is above or below normal — critical for drought detection.

**Drought indices:**
- **VCI** (Vegetation Condition Index) — where current NDVI falls relative to historical min/max, scaled 0–100. 0 = driest ever observed, 100 = greenest ever.
- **TCI** (Temperature Condition Index) — same idea for land surface temperature, inverted (0 = hottest ever).
- **VHI** (Vegetation Health Index) — weighted average of VCI and TCI.

**Derived spectral indices:**
- **LSWI** (Land Surface Water Index) — `(NIR - SWIR1) / (NIR + SWIR1)`. Sensitive to canopy and soil moisture.
- **NDWI** (Normalized Difference Water Index) — similar, more sensitive to open water.

**Static features** — JRC water occurrence (fraction of time water was present 1984–2020), WorldCover land cover fractions (water, built-up, cropland within 20km of ward centroid).

### Temporal schemes

Feature extraction runs once and produces three separate parquets — one per prediction scheme:

| Scheme | How labels are constructed | Seasons |
|--------|---------------------------|---------|
| `biannual` | 2 half-years: LRLD (March–September), SRSD (October–February) | 2/year |
| `quadseasonal` | 4 quarters aligned to Kenyan rain seasons | 4/year |
| `monthly` | Calendar months | 12/year |

Each scheme has a different set of features (particularly the temporal aggregations) and a different trained model bundle.

### Running feature extraction

```bash
# Run with default time window (last 24 months):
./infra/local-pipeline.sh features

# Run with explicit window:
docker compose -f docker-compose.local.yml --profile cli run --rm lmr-cli \
  lmr --mode feature-extract \
  --time-start 2023-04 \
  --time-end 2025-04
```

Feature extraction needs 4 vCPU / 16 GB RAM in production because it loads all historical parquets into memory for anomaly calculations.

---

## Step 2: Preprocessing

**Code:** [`backend/src/lmr/infer/preprocess.py`](../../backend/src/lmr/infer/preprocess.py)

Before inference, features are preprocessed:

1. **NaN imputation** — missing values are filled with per-feature training medians (loaded from `train_medians.json` in the model bundle). This handles wards that had no satellite coverage for a given period.

2. **Scaling** — Ridge regression requires standardized inputs (zero mean, unit variance). A `StandardScaler` fitted during training is applied. The tree-based models (XGBoost, LightGBM, Random Forest) don't need scaling and receive the raw imputed features.

---

## Step 3: Ensemble inference

**Code:** [`backend/src/lmr/infer/ensemble.py`](../../backend/src/lmr/infer/ensemble.py)

Each scheme uses four base models:

| Model | Why it's included |
|-------|------------------|
| XGBoost | Strong non-linear learner, handles feature interactions well |
| LightGBM | Fast gradient boosting, good with sparse features |
| Random Forest | Robust to outliers, provides diversity |
| Ridge Regression | Linear baseline, regularizes against overfitting |

Final prediction = weighted average of the four models, with weights in `ensemble_weights.json`. The monthly scheme adds a stacked meta-learner (a small model trained on base model predictions) for improved accuracy.

### What does the model predict?

The **loss ratio** — the fraction of the herd lost during a season. A value of 0.05 means 5% of livestock expected to die. The risk thresholds from `postprocess.py`:
- **Normal** — loss ratio < 5%
- **Concerning** — 5–10%
- **Critical** — > 10%

### SHAP explanations

After inference, SHAP values are computed for the XGBoost model (chosen because tree SHAP is exact and fast). For each ward prediction, the top 5 features by absolute SHAP magnitude are recorded. These appear in the Prism tooltip when you click a ward.

Feature labels (the human-readable names shown in the tooltip) are configured in the `feature_labels:` section of `datasets.yaml`.

---

## Step 4: Postprocessing and output

**Code:** [`backend/src/lmr/infer/postprocess.py`](../../backend/src/lmr/infer/postprocess.py)

Outputs three files per scheme per prediction date:

**`ward_predictions.csv`** — flat table, one row per ward:
```
pcode, ward_name, mean_predicted_loss_ratio, median_predicted_loss_ratio, 
confidence, risk_level, n_observations, top_feature_1, top_feature_1_importance, ...
```

**`ward_predictions.geojson`** — same data joined to ward geometries. This is what the API serves to Prism.

**`ward_predictions.tif`** — a 3-band COG:
- Band 1: loss ratio (0.0–1.0)
- Band 2: confidence (0.0–1.0)  
- Band 3: risk level encoded (0=Normal, 1=Concerning, 2=Critical)

The TIF is used for the raster visualization layer in Prism (colored by loss ratio value).

### Date encoding for season-based schemes

Biannual and quadseasonal predictions are associated with a season (e.g., "LRLD 2025") rather than a specific date. To be compatible with Prism's date picker, each season is mapped to its end date:

- Biannual LRLD (March–September) → `{year}_09_30`
- Biannual SRSD (October–February) → `{year+1}_02_28`
- Monthly → `{year}_{month:02d}_01`

All predictions from all schemes go into `predictions/livestock-mortality/{YYYY_MM_DD}/`. Each scheme's `dates` array in `layers.json` lists only the dates that belong to that scheme — so even though they share a folder, Prism only shows each date under the correct layer.

---

## Running inference manually

```bash
# Run all three schemes:
./infra/local-pipeline.sh infer

# Or run a single scheme:
docker compose -f docker-compose.local.yml --profile cli run --rm lmr-cli \
  lmr --mode infer --scheme biannual

docker compose -f docker-compose.local.yml --profile cli run --rm lmr-cli \
  lmr --mode infer --scheme quadseasonal

docker compose -f docker-compose.local.yml --profile cli run --rm lmr-cli \
  lmr --mode infer --scheme monthly
```

---

## The model bundle

The models are stored in S3 as self-contained bundles. Each scheme has its own subfolder:

```
models/inference_bundle/
  biannual/
    xgboost_model.joblib      ← trained XGBoost
    lgbm_model.joblib         ← trained LightGBM
    rf_model.joblib           ← trained Random Forest
    ridge_model.joblib        ← trained Ridge
    ensemble_weights.json     ← per-model weights [0.4, 0.3, 0.2, 0.1]
    feature_names.json        ← ordered feature column list (must match training)
    train_medians.json        ← imputation values for missing features
    feature_scaler.joblib     ← StandardScaler for Ridge inputs
    run_metadata.json         ← training mean (used for risk threshold calibration)
  quadseasonal/
    (same 9 files)
  monthly/
    (same 9 files + meta_model.joblib + meta_scaler.joblib + meta_feature_names.json + ward_encoding.json)
```

The bundle was produced by the ML training pipeline in the [`livestock_mortality`](../../../livestock_mortality/) repo and uploaded to S3. To use a retrained model, replace the `.joblib` files and update `ensemble_weights.json` and `feature_names.json`.

---

## How to explore intermediate results

After running the pipeline, you can inspect the intermediate files:

```bash
# Open MinIO console and browse to inference/
open http://localhost:9001

# Or use the Python parquet reader:
# Note: --entrypoint uv is required because the image ENTRYPOINT is "uv run --no-sync lmr"
docker compose -f docker-compose.local.yml --profile cli run --rm --entrypoint uv lmr-cli \
  run --no-sync python3 -c "
import boto3, pandas as pd, io
s3 = boto3.client('s3', endpoint_url='http://minio:9000',
    aws_access_key_id='minioadmin', aws_secret_access_key='minioadmin')
# Find the most recent ward_features directory
resp = s3.list_objects_v2(Bucket='lmr-data-cogs-local', Prefix='inference/ward_features_')
dirs = sorted({k['Key'].split('/')[1] for k in resp.get('Contents', [])})
key = f'inference/{dirs[-1]}/ward_features_biannual.parquet'
print('Reading:', key)
obj = s3.get_object(Bucket='lmr-data-cogs-local', Key=key)
df = pd.read_parquet(io.BytesIO(obj['Body'].read()))
print(df.head())
print(df.columns.tolist())
"
```

Or use the API (after starting lmr-serve):
```bash
# See available prediction dates:
curl http://localhost:8000/predictions/livestock-mortality/dates

# Get ward data for a specific date:
curl http://localhost:8000/predictions/livestock-mortality/2025-09-30
```

---

## Connection to the training repo

The inference code in this repo consumes models trained in the [`livestock_mortality`](../../../livestock_mortality/) repo. That repo contains:
- Jupyter notebooks for EDA and feature engineering experimentation
- SageMaker training pipelines
- Hyperparameter tuning
- Model evaluation

The interface between the two repos is the model bundle format. As long as a new model produces the same bundle file layout and expects features in the order listed in `feature_names.json`, it will work with this inference pipeline without any code changes.

---

## Next steps

- [Tutorial 4: Backend API](04-backend-api.md) — how the serve layer exposes predictions to the frontend
- [Tutorial 5: AWS Deployment](05-aws-deployment.md) — running this pipeline on AWS automatically
