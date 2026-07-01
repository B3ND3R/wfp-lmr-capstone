# Tutorial 4: Backend API

This tutorial explains how the serve layer works — what the FastAPI application does, how TiTiler serves raster tiles, and how to explore and use the API endpoints.

---

## What the serve component does

The serve container runs an always-on web server that does two things:

1. **Serves map tiles** — reads COG files from S3 and returns image tiles that the browser renders on the map (via TiTiler)
2. **Serves prediction data** — reads ward prediction GeoJSON from S3 and returns structured JSON that Prism uses to color and annotate ward polygons

Without the serve container, the Prism frontend has no data to show.

**Code:** [`backend/src/lmr/serve/`](../../backend/src/lmr/serve/)

---

## Technology overview

### FastAPI

FastAPI is a modern Python web framework. If you've used Flask, it's similar but with automatic request validation and built-in API documentation. The routes are in [`backend/src/lmr/serve/routes.py`](../../backend/src/lmr/serve/routes.py).

Every time you see `@router.get("/some/path")` in that file, that's an API endpoint. FastAPI automatically handles parsing query parameters, returning JSON, and generating error responses.

### TiTiler

TiTiler is a specialized library for serving map tiles from COG files. It's mounted into the FastAPI app at the `/cog` prefix:

```python
app.mount("/cog", create_router_from_config())
```

This means any request to `/cog/tiles/...` is handled by TiTiler, not our code. TiTiler reads the COG directly from S3 using GDAL's `/vsis3/` virtual filesystem — it sends HTTP range requests to S3 to fetch only the tiles it needs for the current zoom level, without downloading whole files.

### How does Prism get tiles?

When you pan/zoom the map in Prism, the browser sends requests like:
```
GET /cog/tiles/WebMercatorQuad/8/150/95@1x?url=s3://lmr-data-cogs-local/ingested/modis-ndvi/2025_01_17/250m_16_days_NDVI.tif
```

`8/150/95` is a tile coordinate (zoom level 8, column 150, row 95). TiTiler opens the COG from the `url` parameter, reads just the pixels for that tile using the COG's overview pyramid, applies a colormap, and returns a PNG image. The browser renders hundreds of these tiles to compose the full map view.

---

## API endpoints explained

Start the server locally with:
```bash
docker compose -f docker-compose.local.yml up -d lmr-serve
```

Then explore at http://localhost:8000.

### `GET /health`

Health check endpoint. Returns `{"status": "ok"}`. AWS's load balancer pings this every 30 seconds to confirm the container is alive. If it returns a non-200 status, the load balancer stops sending traffic to that container.

```bash
curl http://localhost:8000/health
```

### `GET /collections`

Lists all enabled datasets with their available dates.

```bash
curl http://localhost:8000/collections | python3 -m json.tool
```

Example response (abbreviated):
```json
{
  "collections": [
    {
      "name": "modis-ndvi",
      "collection": "modis-13Q1-061",
      "assets": ["250m_16_days_NDVI"],
      "available_dates": ["2025_01_01", "2025_01_17", "2025_02_02", ...],
      "count": 48
    },
    ...
  ]
}
```

Prism calls this endpoint at startup to populate the date pickers for each layer.

### `GET /tile_url?collection=&date=&asset=`

Returns the TiTiler tile URL template for a specific dataset and date. Prism uses this to construct the tile request URLs.

```bash
curl "http://localhost:8000/tile_url?collection=modis-ndvi&date=2025_01_17&asset=250m_16_days_NDVI"
```

Response:
```json
{
  "tile_url": "http://localhost:8000/cog/tiles/WebMercatorQuad/{z}/{x}/{y}@1x?url=s3://lmr-data-cogs-local/ingested/modis-ndvi/2025_01_17/250m_16_days_NDVI.tif",
  "s3_url": "s3://lmr-data-cogs-local/...",
  "collection": "modis-ndvi",
  "date": "2025_01_17",
  "asset": "250m_16_days_NDVI"
}
```

The `{z}/{x}/{y}` placeholders are filled in by the browser's map library (MapLibre) as you pan and zoom.

### `GET /raster_geotiff?collection=&date=&asset=`

Returns a presigned S3 URL for downloading the full COG file. Presigned URLs are time-limited S3 links that allow direct download without AWS credentials (the URL has an embedded signature). Useful if you want to download raw imagery from the browser.

```bash
curl "http://localhost:8000/raster_geotiff?collection=modis-ndvi&date=2025_01_17&asset=250m_16_days_NDVI"
```

### `GET /predictions/livestock-mortality/dates`

Lists all available prediction dates.

```bash
curl http://localhost:8000/predictions/livestock-mortality/dates
```

Response:
```json
{"dates": ["2024_03_31", "2024_09_30", "2025_02_28", "2025_09_30", ...]}
```

### `GET /predictions/{model_type}/{date}`

The most important endpoint for Prism's prediction layer. Returns ward-level prediction data as a flat JSON list.

```bash
# model_type can be:
#   livestock-mortality-biannual
#   livestock-mortality-quadseasonal
#   livestock-mortality-monthly
#   livestock-mortality (generic alias)
#
# Make sure to change the date in the URL to one you have predictions for.
# You can look at localhost:9001 and navigate to predictions/livestock-mortality to see what dates are available.

curl "http://localhost:8000/predictions/livestock-mortality-biannual/2025-09-30"
```

Response format:
```json
{
  "DataList": [
    {
      "pcode": "KE0740",
      "mean_predicted_loss_ratio": 0.0312,
      "median_predicted_loss_ratio": 0.0298,
      "confidence": 0.78,
      "risk_level": "Normal",
      "risk_level_encoded": 0,
      "n_observations": 47,
      "top_feature_1": "NDVI Anomaly",
      "top_feature_1_importance": 0.1843,
      "top_feature_2": "Precipitation (3-mo avg)",
      "top_feature_2_importance": 0.1521,
      ...
    },
    ... (one entry per ward)
  ]
}
```

Prism joins this data to ward polygons by `pcode`, colors them by `risk_level_encoded`, and shows the other fields in a tooltip on click.

### `GET /cog/tiles/WebMercatorQuad/{z}/{x}/{y}`

TiTiler's tile endpoint. You don't call this directly — it's called by the browser map library for each visible tile. See the TiTiler documentation for parameters like colormaps and rescaling.

---

## How Prism uses the API

Prism is configured via `frontend/kenya_config/layers.json`. Each layer entry specifies:
- `type`: either `static_raster` (satellite imagery) or `admin_level_data` (predictions)
- For rasters: a `tile_url` template with `{YYYY_MM_DD}` placeholder that Prism fills in from the date picker
- For admin data: a `data_url` pointing to the prediction endpoint with `{YYYY_MM_DD}` placeholder, plus which field to color by and what to show in the tooltip

When you select a date in Prism's layer picker:
1. Prism substitutes the date into the URL template
2. For raster layers: the browser fetches tiles via TiTiler
3. For admin layers: Prism fetches the ward JSON from the predictions endpoint, then colors ward polygons using MapLibre's data joins

---

## Auto-generated API documentation

FastAPI generates interactive documentation automatically:

- **Swagger UI:** http://localhost:8000/docs — try any endpoint from the browser, see request/response schemas
- **ReDoc:** http://localhost:8000/redoc — cleaner reading view

---

## Application structure

```
backend/src/lmr/serve/
├── app.py           FastAPI app factory, CORS config, TiTiler mount
├── routes.py        All API endpoints
├── s3.py            S3 helpers: list dates, presigned URLs, fetch JSON
└── titiler_setup.py TiTiler COG tiler factory configuration
```

### CORS configuration

CORS (Cross-Origin Resource Sharing) controls which web origins are allowed to call the API. The browser blocks JavaScript from calling an API on a different domain unless that API explicitly allows it.

The `cors_origins` in `datasets.yaml` configures this:
```yaml
serve:
  cors_origins: ["http://localhost:3000", "http://localhost:8000"]
```

In production this is set to the CloudFront HTTPS URL. If Prism fails to load data with a browser console error like "has been blocked by CORS policy", it means the Prism origin isn't in this list.

---

## Running and debugging locally

```bash
# Start the serve container:
docker compose -f docker-compose.local.yml up -d lmr-serve

# Watch logs:
docker compose -f docker-compose.local.yml logs -f lmr-serve

# Test a tile request directly (zoom=8, x=150, y=95):
# First get the S3 URL for a COG:
S3_URL=$(curl -s "http://localhost:8000/tile_url?collection=modis-ndvi&date=2025_01_17&asset=250m_16_days_NDVI" | python3 -c "import sys,json; print(json.load(sys.stdin)['s3_url'])")

# Then fetch a tile (saves to tile.png):
curl -o tile.png "http://localhost:8000/cog/tiles/WebMercatorQuad/8/150/95@1x?url=${S3_URL}&colormap_name=rdylgn&rescale=0,1"
```

---

## Next steps

- [Tutorial 5: AWS Deployment](05-aws-deployment.md) — deploying the API to AWS behind a load balancer and CloudFront
