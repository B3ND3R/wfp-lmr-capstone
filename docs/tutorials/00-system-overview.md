# Tutorial 0: System Overview

This tutorial explains what the LMR platform is, how its pieces fit together, and introduces the vocabulary you'll need for the rest of the tutorials. Start here before anything else.

---

## What does this system do?

Every 10 days, the platform:

1. **Downloads satellite imagery** of Kenya from NASA and Microsoft (free, publicly available data)
2. **Computes vegetation and weather features** for each of 12 pastoral wards in Marsabit County
3. **Runs ensemble ML models** to predict livestock mortality risk for each ward
4. **Displays the predictions** on an interactive web map that WFP field teams can use

The goal is to give WFP early warning of livestock loss before the next survey cycle — so aid can be pre-positioned rather than reactive.

---

## The pieces and what they do

```
Satellite data    →    Storage    →    Predictions    →    Web map
(ingestion)           (S3/MinIO)       (inference)         (Prism + API)
```

### Ingestion
A Python program that queries satellite data catalogs (STAC), downloads GeoTIFF images, clips them to Kenya, converts them to an efficient format (COG), and stores them. Runs on a schedule.

### Storage (S3 or MinIO locally)
S3 is AWS's cloud file storage. Think of it like a Google Drive bucket that software can read/write programmatically. Locally we use MinIO, which is software that behaves exactly like S3 but runs on your laptop.

### Feature extraction
Reads the stored satellite images and computes the ward-level statistics (means, anomalies, rolling averages, etc.) that the ML models were trained on.

### Inference
Loads pre-trained model files from storage, runs predictions for all wards, and writes prediction GeoJSON/CSV/GeoTIFF back to storage.

### Serve API
A small web server (FastAPI) that the frontend talks to. It reads COG files from S3 and lets the browser fetch map tiles. It also serves prediction data as JSON so the map can color the wards.

### Frontend (Prism)
WFP's open-source geospatial dashboard — React web app with an interactive map. It shows satellite layers and ward-level prediction overlays. We configure it for Kenya but don't modify its source code.

---

## Jargon glossary

| Term | What it means here |
|------|-------------------|
| **COG** (Cloud Optimized GeoTIFF) | A raster image file format designed so a browser or server can fetch just the pixels it needs (e.g., a specific zoom level) without downloading the whole file. Think of it as a JPEG pyramid with HTTP range-request support. |
| **STAC** | SpatioTemporal Asset Catalog — a standard API for finding satellite imagery. Like an index of "here's what imagery exists for this place and time." |
| **TiTiler** | A library that reads COG files and serves them as map tiles (small image squares for each zoom level). We embed it directly in the serve API. |
| **Fargate** | AWS's serverless container service. You give it a Docker container and it runs it without you managing a server. |
| **Step Functions** | AWS's workflow orchestration service. We use it to run feature-extraction and inference in sequence after each ingest. |
| **CloudFront** | AWS's CDN (Content Delivery Network). Acts as HTTPS proxy in front of our API so users get a secure URL. |
| **Amplify** | AWS's static website hosting. We deploy the compiled Prism web app here. |
| **Ward** | An administrative division of Kenya (sub-district level). The 12 Marsabit County wards are the geographic unit for predictions. |
| **pcode** | A short identifier for each ward (e.g., `KE0740` for Marsabit Central). Used as the join key between boundary shapes and prediction data. |
| **SHAP** | SHapley Additive exPlanations — a method for explaining which features drove a model prediction. We show the top-5 SHAP features per ward in the tooltip. |
| **VCI / TCI / VHI** | Vegetation Condition Index, Temperature Condition Index, Vegetation Health Index — standardized drought indices derived from NDVI and LST. Scale 0–100 where 0=worst ever. |
| **Ensemble** | The model combines four base models (XGBoost, LightGBM, Random Forest, Ridge) by weighted average. Monthly predictions additionally use a stacked meta-learner. |
| **Biannual / Quadseasonal / Monthly** | Three temporal granularities at which predictions are made. Biannual = 2 seasons/year (LRLD / SRSD), quadseasonal = 4, monthly = 12. |

---

## How the data flows (end-to-end)

```
NASA / Planetary Computer / CHIRPS / Copernicus
       │
       ▼  (ingest)
S3: ingested/modis-ndvi/2026_01_17/250m_16_days_NDVI.tif    ← COG
S3: stats/modis-ndvi/2026_01_17/ward_stats.parquet           ← zonal stats
S3: parquets/modis-ndvi/modis_ndvi.parquet                   ← wide-format table
       │
       ▼  (feature-extract)
S3: inference/ward_features_.../ward_features_biannual.parquet
       │
       ▼  (infer)
S3: predictions/livestock-mortality/2026_04_01/ward_predictions.geojson
S3: predictions/livestock-mortality/2026_04_01/ward_predictions.tif
       │
       ▼  (serve API + frontend)
Browser: colored ward map + tooltip on click
```

---

## The one Docker image that does four things

Rather than maintaining separate containers for each step, the platform uses a single Docker image (`backend/`) with a `--mode` flag:

```
lmr --mode ingest          # pull and store satellite data
lmr --mode feature-extract # compute ward features from stored data
lmr --mode infer           # run ML predictions
lmr --mode serve           # run the API web server
```

This means you build and test one image. In AWS, Fargate runs the same image in different configurations for each job.

---

## Repo layout quick-reference

```
backend/            Python package — all four modes live here
  src/lmr/
    ingest/         satellite download, COG conversion, S3 upload
    infer/          feature engineering, ensemble, postprocessing
    serve/          FastAPI app + TiTiler tile server
    common/         shared S3 client, logging
  config/
    datasets.yaml   the one config file — datasets, inference, serve settings
    boundaries/     Kenya ward boundary GeoJSON

frontend/           Prism configuration (Kenya-specific)
  kenya_config/     layers.json, prism.json, admin boundaries

infra/              AWS deployment scripts and CloudFormation templates
  deploy-all.sh     one-command full deploy
  cloudformation/   11 nested templates that describe every AWS resource

sagemaker-pipeline/ ML training reference (not needed for deployment)
docs/tutorials/     ← you are here
```

---

## Where to go next

- **Want to run it on your laptop?** → [Tutorial 1: Local Setup](01-local-setup.md)
- **Want to understand data ingestion in detail?** → [Tutorial 2: Data Ingestion](02-data-ingestion.md)
- **Want to understand how predictions are made?** → [Tutorial 3: Inference Pipeline](03-inference-pipeline.md)
- **Want to understand the API?** → [Tutorial 4: Backend API](04-backend-api.md)
- **Ready to deploy to AWS?** → [Tutorial 5: AWS Deployment](05-aws-deployment.md)
