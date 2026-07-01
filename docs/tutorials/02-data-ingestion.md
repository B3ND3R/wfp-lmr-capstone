# Tutorial 2: Data Ingestion

This tutorial explains how the LMR platform ingests satellite data — where it comes from, how it's processed, and how to work with the ingestion pipeline.

---

## Overview

Ingestion pulls satellite imagery from public data catalogs, processes it into an efficient format (COG), computes per-ward statistics, and stores everything in S3 (or MinIO locally).

```
Public satellite catalogs
  ├── Planetary Computer (MODIS NDVI, LST, surface reflectance, JRC water, WorldCover)
  ├── NASA Earthdata    (MODIS ET/PET — 8-day gap-filled)
  ├── CHIRPS HTTP       (monthly rainfall, no auth required)
  └── Copernicus CDS    (ERA5-Land soil moisture)
        │
        ▼  lmr --mode ingest
        │
        ├── ingested/{dataset}/{date}/{asset}.tif       ← COG rasters
        ├── stats/{dataset}/{date}/ward_stats.parquet   ← per-ward statistics
        └── manifests/ingest-{timestamp}.json           ← run log
```

---

## What's a STAC catalog?

STAC (SpatioTemporal Asset Catalog) is a standard API for finding satellite imagery. Instead of you needing to know where specific files are, you query a STAC endpoint with:
- A bounding box (where)
- A date range (when)
- A collection name (which dataset)

And it returns a list of matching assets with download URLs.

Microsoft Planetary Computer (PC) hosts a STAC catalog with dozens of satellite collections including all the MODIS products we use. The code in [`backend/src/lmr/ingest/stac_client.py`](../../backend/src/lmr/ingest/stac_client.py) handles these queries.

NASA Earthdata has its own CMR STAC catalog, used for the 8-day MODIS ET/PET product that Microsoft dropped from Planetary Computer after July 2023. CHIRPS rainfall and ERA5-Land soil moisture use their own non-STAC HTTP/API access patterns.

---

## What's a COG?

A Cloud Optimized GeoTIFF (COG) is a raster image file designed for efficient partial access over HTTP. Regular GeoTIFF files store all pixels sequentially — to get a thumbnail you have to download the whole file. A COG stores:

1. **Tiled layout** — pixels organized in 256×256 tiles rather than row-by-row
2. **Overviews (pyramids)** — pre-computed lower-resolution versions (1/2, 1/4, 1/8 size)
3. **Metadata header first** — the file's index is at the front, so software can learn the file layout with a tiny initial request

The result: a browser viewing the map at zoom level 8 only fetches the overview tiles it needs for that zoom level, not the full 250m-resolution image.

**Code:** [`backend/src/lmr/ingest/cog.py`](../../backend/src/lmr/ingest/cog.py) — downloads the raw asset, clips to Kenya bbox, reprojects to EPSG:4326 (standard lat/lon), applies DEFLATE compression, builds overviews, and validates the output is a proper COG.

---

## The datasets

All datasets are configured in [`backend/config/datasets.yaml`](../../backend/config/datasets.yaml). The local-offline branch has 7 enabled datasets (the ones the models actually use):

| Dataset | Source | Cadence | Resolution | Use in model |
|---------|--------|---------|------------|--------------|
| MODIS NDVI | Planetary Computer | 16-day | 250m | Primary vegetation signal |
| MODIS LST Day | Planetary Computer | 8-day | 1km | Temperature condition |
| MODIS Surface Reflectance (NIR, SWIR1) | Planetary Computer | 8-day | 500m | LSWI, NDWI features |
| CHIRPS Rainfall | UCSB direct HTTP | Monthly | 5km | Precipitation features |
| ERA5-Land Soil Moisture (4 layers) | Copernicus CDS | Monthly | 9km | Soil moisture features |
| JRC Water Occurrence | Planetary Computer | Static | 30m | Ward water characteristics |
| ESA WorldCover | Planetary Computer | Static | 100m* | Land cover fractions |

*100m locally; 10m in production — see [Tutorial 1](01-local-setup.md) for why.

Production (`main` branch) also ingests MODIS EVI, LAI, FPAR, LST Night, ET/PET 8-day, and GPP, but these don't feed any of the three trained model schemes.

---

## Zonal statistics

After downloading each COG, the ingestion pipeline computes per-ward summary statistics. For each of the 12 Marsabit wards:

- **mean, min, max, std, median** of all pixel values that fall within the ward polygon
- Stored as a parquet file alongside the COG

This is the bridge from raster images (pixels) to tabular data (rows = wards, columns = statistics). The ward boundary file lives at [`backend/config/boundaries/kenya_wards.geojson`](../../backend/config/boundaries/kenya_wards.geojson).

**Code:** [`backend/src/lmr/ingest/zonal.py`](../../backend/src/lmr/ingest/zonal.py)

---

## The parquet bridge (local-offline specific)

For MODIS datasets (NDVI, LST, surface reflectance), the ingestion pipeline only produces COGs and per-date parquets. The feature extraction step needs a **wide-format parquet** — one row per ward per date, all dates in a single file — for efficient feature engineering.

The script [`infra/build_parquets.py`](../../infra/build_parquets.py) builds these wide-format parquets by reading the COGs from MinIO, sampling a 3×3 grid of points within each ward, applying MODIS scale factors (÷10000 for NDVI/reflectance, ×0.02 for LST to convert to Kelvin), and writing the combined table.

For CHIRPS and ERA5-Land, the parquet bridge runs automatically during ingestion (they have `parquet_bridge:` config blocks in datasets.yaml).

**Why scale factors?** MODIS stores NDVI as integers in the range -10000 to 10000 to save space. Dividing by 10000 gives the true float value (-1.0 to 1.0). LST is stored as DN units that map to Kelvin via a ×0.02 scale factor. The feature engineering code expects these calibrated values — feeding raw DNs into the model would produce nonsensical features.

---

## Running ingestion manually

```bash
# Run full ingestion (all enabled datasets, incremental from last run):
./infra/local-pipeline.sh ingest

# Or run directly in a container with custom date range:
docker compose -f docker-compose.local.yml --profile cli run --rm lmr-cli \
  lmr --mode ingest --config config/datasets.yaml \
  --start-date 2025-01-01 --end-date 2025-03-31

# Rebuild parquets after ingest:
./infra/local-pipeline.sh parquets
```

Ingestion is **incremental by default** — it reads the most recent date already in S3 for each dataset and only fetches newer data. Pass `--start-date` to force a backfill.

---

## How to enable or disable a dataset

Edit [`backend/config/datasets.yaml`](../../backend/config/datasets.yaml):

```yaml
datasets:
  - name: "modis-evi"
    enabled: false    # ← change to true to enable
    collection: "modis-13Q1-061"
    assets: ["250m_16_days_EVI"]
    ...
```

No code changes required — the ingestion loop reads this config at startup and skips disabled datasets.

> Note: enabling a new dataset requires re-running ingestion to backfill historical data, and may require updating `DEFAULT_SKIP_COLLECTIONS` in `backend/src/lmr/infer/feature_extract.py` if it's not used by the models (so feature extraction doesn't crash looking for a parquet that doesn't exist).

---

## How to add a new geographic area

The `admin_levels` config section controls which wards get zonal statistics. To add Turkana County alongside Marsabit:

```yaml
admin_levels:
  - level: 3
    filter:
      field: "first_dist"
      values: ["Marsabit", "Turkana"]   # ← just add here
```

No code changes needed. The ward boundary file already has all Kenya wards — the filter just controls which ones get stats computed.

---

## S3 storage layout

```
lmr-data-cogs-local/        (or lmr-data-cogs-dev on AWS)
  ingested/
    modis-ndvi/
      2025_01_17/
        250m_16_days_NDVI.tif      ← COG
    modis-lst-day/
      2025_01_17/
        LST_Day_1km.tif
    chirps-rainfall/
      2025_01_01/
        ppt.tif
  stats/
    modis-ndvi/
      2025_01_17/
        ward_stats.parquet          ← {pcode, mean, min, max, std, median}
  parquets/
    modis-ndvi/
      modis_ndvi.parquet           ← wide format: {pcode, date, NDVI_mean, ...}
  manifests/
    ingest-2025-01-17T00:00:00Z.json   ← run log (triggers Step Functions on AWS)
```

Date folders use **underscore format** (`YYYY_MM_DD`) to match Prism's `{YYYY_MM_DD}` template syntax.

---

## What happens in production (AWS)

In production, EventBridge fires a scheduled rule every 10 days. This triggers an ECS Fargate task running `lmr --mode ingest`. When it completes, it writes a manifest file to S3. An EventBridge rule watches the `manifests/` prefix and fires a Lambda function. The Lambda starts a Step Functions state machine that runs feature extraction and inference.

You don't need to trigger anything manually in production — the whole chain is automatic.

---

## Dataset lags

Some datasets have publication delays:
- **CHIRPS** — ~2 month lag. HTTP 404s for recent months are normal; the code skips them gracefully.
- **ERA5-Land** — ~3 month lag. Requests for unpublished months raise an IndexError that is caught and logged; the run continues.
- **MODIS** — usually available within a few days of acquisition.

This means fresh predictions will typically use data that's 1–3 months old for the precipitation and soil moisture features — accounted for in the model's training setup.

---

## Next steps

- [Tutorial 3: Inference Pipeline](03-inference-pipeline.md) — how features are built and predictions generated
- [Tutorial 4: Backend API](04-backend-api.md) — how the API serves this data to the frontend
