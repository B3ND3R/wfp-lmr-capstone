# Tutorial 1: Local Setup

This tutorial walks through running the full LMR platform on your laptop. By the end you'll have the web map, API, and a fresh batch of predictions all running locally — no AWS account needed.

**Time estimate:** 1–2 hours of setup + several hours of ingest time (mostly waiting for downloads).

---

## Prerequisites

You need four things installed before you start:

**Docker Desktop** — the container runtime. Everything runs inside Docker, so you don't need Python, Node, or any other language toolchain installed on your machine.

> Why Docker? The ingestion code needs GDAL (a complex geospatial library) plus Python dependencies. Distributing that as a Docker image means you don't need to install any of that locally.

Download from https://www.docker.com/products/docker-desktop and install it. Then **increase the memory limit**:
- macOS: Docker Desktop → Settings → Resources → Memory → set to **8 GB**
- Windows (WSL2): create/edit `~/.wslconfig` with `[wsl2]` then `memory=8GB`, then run `wsl --shutdown`

The default 4 GB limit will cause the WorldCover satellite merge step to crash with an out-of-memory error.

**A free NASA Earthdata account** — needed to download 8-day ET/PET satellite data.
Sign up at https://urs.earthdata.nasa.gov/users/new (just an email and password).

**A free Copernicus CDS account** — needed for ERA5-Land soil moisture data.
Sign up at https://cds.climate.copernicus.eu/ and then accept the ERA5-Land licence at:
https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-monthly-means?tab=download#manage-licences

Your API key is on your CDS profile page after logging in.

**The model bundle** — the pre-trained `.joblib` model files. These are not in the git repo (too large). Get them from your team. The bundle should contain:
```
geoBoundaries-KEN-ADM3.geojson
inference_bundle/
  biannual/    (9 model files)
  quadseasonal/ (9 model files)
  monthly/     (13 model files including meta-learner)
```
Place the whole bundle folder at `~/lmr-bundle/` on your machine.

---

## Step 1: Get the repository

```bash
git clone -b abhas-local-testing https://github.com/ConorHuh/wfp-lmr-capstone.git
cd wfp-lmr-capstone
```

> **Why this branch?** The `abhas-local-testing` branch has local-specific changes: it points storage at a local MinIO server instead of AWS S3, uses 2-year lookback windows (vs. 3 years in production) to fit on a laptop, disables unused satellite datasets, and reduces WorldCover resolution from 10m to 100m to avoid OOM crashes. The `main` branch targets AWS and won't run locally without these changes.

---

## Step 2: Create the credentials file

From inside the repo directory:

```bash
cat > .env <<EOF
EARTHDATA_USERNAME=your_earthdata_username
EARTHDATA_PASSWORD=your_earthdata_password
CDSAPI_URL=https://cds.climate.copernicus.eu/api
CDSAPI_KEY=your_cds_personal_access_token
EOF
chmod 600 .env
```

Edit `.env` with a text editor to replace the placeholder values with your actual credentials.

> The `.env` file is in `.gitignore` — it will never be accidentally committed.

---

## Step 3: Start MinIO (local S3)

MinIO is an open-source S3-compatible storage server. The platform's code uses standard S3 API calls, and when running locally those calls hit MinIO instead of AWS.

```bash
docker compose -f docker-compose.local.yml up -d minio
```

Wait a few seconds, then verify it started:
```bash
docker compose -f docker-compose.local.yml ps
```
You should see `minio` with status `running`. The MinIO web console is at http://localhost:9001 (login: `minioadmin` / `minioadmin`).

---

## Step 4: Upload the model bundle

The model `.joblib` files need to be in MinIO before inference can run. The bootstrap script does this:

```bash
./infra/local-bootstrap.sh
```

If your bundle is not at `~/lmr-bundle/`, pass the path explicitly:
```bash
BUNDLE_DIR=/path/to/your/bundle ./infra/local-bootstrap.sh
```

This uses a temporary `minio/mc` container to upload the bundle — no `mc` binary needs to be installed on your host. Verify it worked by opening http://localhost:9001, logging in, and browsing to the `lmr-data-cogs-local` bucket — you should see a `models/` prefix.

---

## Step 5: Run the data pipeline

The pipeline has four stages. You can run them individually or all at once.

### Option A: All at once (simplest)
```bash
./infra/test-pipeline.sh --window 2months
```
This runs ingest + parquets + features + infer for the past 2 months and starts the serve + frontend automatically. Takes 30–60 minutes. When complete you'll see `✓ ALL GREEN`.

For more coverage (better predictions):
```bash
./infra/test-pipeline.sh --window 2years    # several hours
./infra/test-pipeline.sh --window 5years    # overnight
```

### Option B: Stage by stage (for understanding what each step does)

```bash
# Stage 1: Download satellite imagery and convert to COG files in MinIO
./infra/local-pipeline.sh ingest

# Stage 2: Build wide-format parquet tables from the COG files
# (This is a local-only step — production builds parquets differently)
./infra/local-pipeline.sh parquets

# Stage 3: Compute ward-level features for inference
./infra/local-pipeline.sh features

# Stage 4: Run the ensemble models and write predictions
./infra/local-pipeline.sh infer
```

> **What's taking so long during ingest?** The platform downloads 2 years of MODIS NDVI, LST, surface reflectance, CHIRPS rainfall, ERA5 soil moisture, and static JRC water/WorldCover datasets for all of Kenya. That's gigabytes of raster data being reprojected and converted. You can watch progress with `docker logs -f <container_name>` or browse the MinIO console.

---

## Step 6: Start the API and frontend

```bash
docker compose -f docker-compose.local.yml up -d lmr-serve frontend
```

This starts two more containers:
- `lmr-serve`: the FastAPI + TiTiler server on port 8000
- `frontend`: the compiled Prism web app served by nginx on port 3000

---

## Step 7: Verify everything works

Open these URLs in your browser:

| URL | Expected result |
|-----|-----------------|
| http://localhost:3000 | Prism map of Kenya, centered on Marsabit County |
| http://localhost:8000/health | `{"status":"ok"}` |
| http://localhost:8000/collections | JSON list of datasets with available dates |
| http://localhost:8000/predictions/livestock-mortality/dates | JSON list of prediction dates |
| http://localhost:9001 | MinIO console (login: minioadmin / minioadmin) |

In the Prism UI:
- Look for layer categories in the left panel — you should see vegetation, temperature, and prediction layers
- Select a prediction layer and click a ward polygon — a tooltip should appear with risk level, confidence, and top driving features

---

## Re-running after the first pass

On subsequent runs you can skip the bootstrap (bundle is already uploaded) and skip ingest (data already in MinIO):

```bash
# Re-run everything (faster — skips bundle upload):
./infra/test-pipeline.sh --window 2months --skip-bootstrap

# Re-run only feature extraction and inference (skips ingest too):
./infra/test-pipeline.sh --window 2months --skip-bootstrap --skip-ingest
```

---

## Stopping and cleaning up

```bash
# Stop all containers (preserves data in ~/lmr-local-data):
docker compose -f docker-compose.local.yml down

# Stop and remove all data (full reset):
docker compose -f docker-compose.local.yml down -v
rm -rf ~/lmr-local-data
```

---

## Troubleshooting

**Ingest container exits silently during WorldCover** — it ran out of memory. Increase Docker Desktop's memory limit to 8 GB (see Prerequisites) and try again.

**`http://localhost:3000` shows a blank map or "Dashboard configuration is not valid JSON"** — the `frontend/kenya_config/dashboard.json` file must exist and contain `[]`. Check that this file is present in the repo.

**The ward predictions layer shows no data** — check `http://localhost:8000/predictions/livestock-mortality/dates`. If that returns an empty list, ingest and inference haven't produced any predictions yet. If it returns dates, check `http://localhost:8000/predictions/livestock-mortality/{date}` with one of the listed dates to see if the data is there.

**"Request failed for fetching admin level data" in the browser console** — usually a date mismatch. The layers.json `dates` array is refreshed by the pipeline scripts. If you added new data, rebuild the frontend image: `docker compose -f docker-compose.local.yml build frontend && docker compose -f docker-compose.local.yml up -d frontend`.

**TiTiler logs `404` for s3:// URLs** — the serve container is missing the MinIO endpoint override environment variables. Check `docker-compose.local.yml` for the `AWS_ENDPOINT_URL`, `AWS_S3_ENDPOINT`, `AWS_VIRTUAL_HOSTING=FALSE`, `AWS_HTTPS=NO` variables on the `lmr-serve` service.

---

## What's next?

- [Tutorial 2: Data Ingestion](02-data-ingestion.md) — how satellite data is downloaded and processed
- [Tutorial 3: Inference Pipeline](03-inference-pipeline.md) — how the ML models produce predictions
- [Tutorial 4: Backend API](04-backend-api.md) — how the serve API works and how to explore it
