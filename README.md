# GeoFlare

**Geospatial thermal-event intelligence: convert satellite heat detections into persistent, classified and prioritized events for investigation.**

GeoFlare ingests NASA FIRMS observations, correlates them into events, enriches them with geographic and historical context, classifies them with machine learning, and surfaces risk-ranked results in an interactive map dashboard. Its current live ingestion coverage is an India-region bounding box, not worldwide monitoring.

## What GeoFlare does

- Polls near-real-time VIIRS NOAA-20 FIRMS data approximately every 15 minutes, querying the previous five days.
- Deduplicates observations and maintains the lifecycle and history of geographically related events.
- Enriches events with OpenStreetMap infrastructure proximity, ESA WorldCover land-cover classes, thermal intensity and location history.
- Classifies thermal sources using a Random Forest and flags low-confidence classifications as uncertain.
- Computes an explainable event-priority score and exposes active events through JSON, GeoJSON and an interactive React dashboard.

> GeoFlare is an investigative decision-support prototype, not an official emergency warning service. Satellite thermal anomalies are not necessarily wildfires; its risk score is not a calibrated physical fire-danger probability.

## System architecture

```mermaid
flowchart LR
    A[NASA FIRMS - VIIRS] --> B[Scheduled ingestion and deduplication]
    B --> C[(PostgreSQL + PostGIS)]
    C --> D[Event lifecycle and location history]
    D --> E[Feature enrichment]
    O[OpenStreetMap] --> E
    W[ESA WorldCover] --> E
    E --> F[Random Forest classifier]
    F --> G[Explainable risk scoring]
    G --> C
    C --> H[FastAPI JSON / GeoJSON]
    H --> I[React map dashboard]
```

| Component | Technology |
| --- | --- |
| Backend | Python 3.12, FastAPI, Uvicorn, SQLAlchemy, GeoAlchemy2 |
| Database | PostgreSQL with PostGIS (Supabase supported) |
| Frontend | React, Vite, Leaflet |
| Geospatial processing | Pandas, SciPy, Rasterio, OpenStreetMap, ESA WorldCover |
| ML | scikit-learn Random Forest, Joblib, label encoder |
| Data source | NASA FIRMS VIIRS NOAA-20 near-real-time observations |

## Getting started

### 1. Prerequisites

- Git, [uv](https://docs.astral.sh/uv/) and Python 3.12.
- Node.js 20.19+ in the 20.x line or 22.12+ and npm (Node 22 LTS recommended; Vite's committed dependency engine requirement).
- PostgreSQL with the PostGIS extension available, or a Supabase project with PostGIS enabled.
- A [NASA FIRMS MAP_KEY](https://firms.modaps.eosdis.nasa.gov/api/area/) for live ingestion.
- Internet access to obtain OSM context and WorldCover tiles, and storage for those datasets. Full regional OSM collection can be time-consuming.

### 2. Clone and install

```bash
git clone https://github.com/Phinix-Morgan/GeoFlare.git
cd GeoFlare
uv python install 3.12
uv sync --locked
cp .env.example .env
cp frontend/.env.example frontend/.env
```

On Windows PowerShell, use `Copy-Item` instead of `cp` if needed. Edit the two environment files before starting the application. Never commit database credentials or API keys.

### 3. Configure the backend and frontend

Root `.env`:

```dotenv
DATABASE_URL=postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE
FIRMS_MAP_KEY=YOUR_NASA_FIRMS_MAP_KEY
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

For Supabase, use the Session pooler connection URI from the dashboard, changing the scheme to `postgresql+psycopg://` as in the committed example file. Percent-encode special characters in database credentials. Make sure the DB user can access the schema and tables.

Frontend `frontend/.env`:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Vite embeds this variable at build time; rebuild the frontend after changing the API origin. No Gemini key is required for the current live API: a separate Gemini helper exists in source but is not wired into a published endpoint.

### 4. Provision a fresh database

Enable PostGIS through your database administration interface (or execute `CREATE EXTENSION IF NOT EXISTS postgis;` with an authorized database role; ensure spatial types/functions are accessible in the connection search path).

The repository defines the schema in [backend/models.py](backend/models.py), but does not ship a migration system. For an empty development database, initialize the current SQLAlchemy schema from the repository root:

```bash
uv run python -c "from backend.db import engine; from backend.models import Base; Base.metadata.create_all(engine)"
uv run python -m backend.test_db
```

Verify these tables exist: `thermal_observations`, `location_history`, `fire_events`, `event_observations`. The initializer is not a migration for an existing database; do not use it as a substitute for reviewed schema changes.

### 5. Prepare geographic context

The live intelligence pipeline requires `backend/data/osm/osm_context_points.csv`, which is not committed. Either provide a compatible regional file (columns `category`, `latitude`, `longitude`) or generate it using the included scripts:

```bash
uv run python -m backend.scripts.download_osm_india
uv run python -m backend.scripts.merge_osm_tiles
```

The first script downloads tiled Overpass data and the second merges the downloaded JSON into a context-point CSV. Review download failures and verify completeness before using the output. Respect Overpass service limits; prefer a prepared dataset where possible. The smaller `download_osm_features.py` script is a historical test-region workflow, not a substitute for this India-wide dataset.

The backend downloads required ESA WorldCover 2021 tiles on demand into `backend/data/worldcover/` (with `backend/data/landcover/` as a legacy fallback). Ensure that this directory is writable and the host can access the data source. The tracked sample TIFF under root `data/landcover/` is not a complete live tile cache.

Pretrained classifier artifacts are included in `backend/models/`; retraining is not required for a first run.

### 6. Run the API and dashboard

Terminal 1, repository root:

```bash
uv run uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Terminal 2:

```bash
cd frontend
npm ci
npm run dev
```

Open **http://localhost:5173**. API docs are at http://127.0.0.1:8000/docs.

The backend starts the automatic ingestion task shortly after startup, then waits 15 minutes between cycles. On a fresh database, the dashboard remains empty until observations have been ingested successfully. Inspect the ingestion status for failures, partial enrichment and upstream delays.

## Using GeoFlare

1. Wait for the first ingestion cycle or request one manually via `POST /ingest`.
2. Explore active thermal events on the map and filter by event classification and risk.
3. Inspect selected event confidence, fire radiative power (FRP), recurrence/persistence, land cover, nearby infrastructure and risk reasons.
4. Distinguish classification confidence from event priority: an uncertain classification can still require review.
5. Check ingestion status and data freshness before interpreting results.

## Backend API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Database connectivity; returns 503 if degraded |
| GET | `/ingestion/status` | Poll interval, last attempt/success, status and summary |
| GET | `/events` | Active events ranked by risk, including context and classification |
| GET | `/events/geojson` | Active events as a GeoJSON FeatureCollection (longitude, latitude) |
| POST | `/ingest` | Trigger ingestion; returns busy when the in-process lock is held |
| GET | `/docs` | Interactive OpenAPI documentation |

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/ingestion/status
curl -X POST http://127.0.0.1:8000/ingest
curl http://127.0.0.1:8000/events/geojson
```

The health endpoint confirms connectivity, not feed completeness or model readiness.

## Machine learning and event intelligence

### Observation and event tracking

NASA detections are persisted once using observation keys. The event engine correlates observations within a 5 km matching radius and a 48-hour event gap, tracks persistence and closes stale events. Location history is maintained separately from individual events. These are configured algorithmic thresholds, not a physical fire boundary.

### Classification

The committed Random Forest expects the 35 features in [feature_names.json](backend/models/feature_names.json): temporal and spatial attributes, FRP and confidence, recurrence statistics, OSM distances/proximity flags, and land-cover indicators. The model distinguishes natural fires, agricultural burning, industrial fires and persistent thermal sources. Predictions below the 0.70 confidence threshold are marked uncertain.

The training labels are derived from contextual/thermal heuristics, rather than independently verified ground-truth incident reports. The data preparation script uses a location-grouped train/test split to reduce location leakage. The model's held-out confusion matrix and feature importance are available in [backend/models](backend/models/); they characterize the training-label task, not validated real-world wildfire detection accuracy.

### Risk scoring

A separate deterministic scoring engine combines thermal intensity, persistence, confidence, predicted source class and proximity/context features. It produces a score and human-readable reasons.

| Score | Priority |
| --- | --- |
| 75–100 | CRITICAL |
| 50–below 75 | HIGH |
| 25–below 50 | MEDIUM |
| 0–below 25 | LOW |

These ranges represent relative investigation priority only. Even a LOW event should not be treated as safe or ignored in actual emergency operations.

### Reproduce training (optional)

The training scripts require generated historical data that is not bundled. Build the historical FIRMS dataset with the download/filter/history and OSM/land-cover enrichment scripts in `backend/scripts/`. Once `backend/data/firms_historical_osm_landcover_features.csv` exists with the required fields:

```bash
uv run python -m backend.scripts.generate_labels
uv run python -m backend.scripts.prepare_ml_dataset
uv run python -m backend.scripts.train_model
```

This produces splits in `backend/data/ml/` and updates model, encoder, feature schema, confusion matrix and feature importance in `backend/models/`. Preserve the shipped artifacts if you want to compare experiments. To evaluate a compatible feature CSV without the live service:

```bash
uv run python -m backend.scripts.predict --input features.csv --output predictions.csv
uv run python -m backend.scripts.score_risk --input predictions.csv --output scored.csv
```

## Project structure

```text
GeoFlare/
├── backend/
│   ├── app/               # FastAPI routes, query pipeline and response schemas
│   ├── db.py              # PostgreSQL connection
│   ├── models.py          # PostGIS ORM schema
│   ├── ingestion.py       # FIRMS ingestion
│   ├── event_engine.py    # Event association and lifecycle
│   ├── location_history.py
│   ├── db_enrichment.py   # Features, classifier and risk integration
│   ├── models/            # Trained artifacts and evaluation outputs
│   ├── scripts/           # Data preparation, training, prediction and scoring
│   └── test_*.py          # Unit and database integration checks
├── frontend/              # React + Vite dashboard
├── data/landcover/        # Sample land-cover raster
├── .env.example
├── pyproject.toml
└── uv.lock
```

## Verification and deployment

```bash
uv run pytest backend/test_ingestion_status.py
# Against a disposable, initialized development database:
uv run python -m backend.test_events
cd frontend
npm run lint
npm run build
```

The repository also includes database/manual integration scripts; some create or remove test records and should not be run against production data. The frontend build output is `frontend/dist/`; host it as static assets and configure `VITE_API_BASE_URL` before building. Serve the API over HTTPS with an explicit allowed frontend origin.

The current ingestion lock, scheduler and status are process-local. A multi-worker API starts multiple ingestion loops; use a single worker for this implementation or move ingestion to a dedicated, coordinated job with persistent status and distributed locking before scaling. The manual ingestion endpoint has no authentication; restrict it before public deployment. Provision DB backups, schema migrations, rate limiting, model/data monitoring and appropriate attribution for the underlying geographic data.

## Limitations and data sources

- Current live acquisition uses a regional bounding box; it is not global coverage or precise national-boundary clipping.
- Satellite revisit, clouds, upstream latency, missed observations and non-fire heat sources affect coverage.
- OSM point coverage and WorldCover raster age/resolution can affect enrichment. Missing enrichment may yield incomplete event intelligence.
- Heuristic training labels and priority scores require independent validation before operational emergency use.

Data providers: [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/), [OpenStreetMap](https://www.openstreetmap.org/copyright), [ESA WorldCover](https://esa-worldcover.org/). Their respective terms and attribution requirements apply.

## License

As stated in the previous README, this project is for internal/demo use unless otherwise specified by the repository owner. No standalone project license file is included. Upstream dataset terms remain separate.
