# Plov Chrok — Phnom Penh Road-Flood Susceptibility Data Pipeline

Reproducible Python geospatial data-acquisition and road-level feature-engineering pipeline for **Plov Chrok** (Phnom Penh, Cambodia). It prepares terrain, drainage-proximity, and Earth Engine land-cover/hydrology/rainfall features for relative road-flood susceptibility modeling (not real-time flood forecasting).

## Feature Overview

| Output | Machine-learning feature |
| :--- | :--- |
| Elevation TIFF | Road elevation (m) |
| Slope TIFF | Terrain steepness (degrees) |

## Setup & Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Google Earth Engine (GEE) Authentication

Stages 4–6 (`ESA/WorldCover/v200`, `WWF/HydroSHEDS/15ACC`, and `UCSB-CHG/CHIRPS/DAILY`) require GEE authentication and a Google Cloud project ID:

```bash
earthengine authenticate
export EE_PROJECT="your-gcp-project-id"
```

## Execution Order

Run the full restartable pipeline (skips valid cached outputs unless `--refresh` is passed):

```bash
python run_pipeline.py --buffer-m 30 --ee-project "$EE_PROJECT"
```

Or run individual stages in order:

1. `python -m src.boundaries` — Phnom Penh administrative boundary (`data/boundaries/phnom_penh_boundary.gpkg`)
2. `python -m src.osm_download` — OSM drivable roads, waterways, and waterbodies (`data/raw/*.gpkg`)
3. `python -m src.dem_processing` — Validate local Copernicus GLO-30 & FABDEM rasters, reproject/clip to `EPSG:32648` (30 m), and compute Horn 3×3 slope (`data/processed/*.tif`)
4. `src/worldcover_features.py` — ESA WorldCover v200 road-buffer percentages via GEE
5. `src/hydrology_features.py` — HydroSHEDS 15ACC flow accumulation via GEE
6. `src/rainfall_features.py` — CHIRPS Daily historical rainfall summaries via GEE
7. `python -m src.road_feature_join` — Road-level feature join (`data/features/phnom_penh_road_features.gpkg` & `.csv`)
8. `python -m src.validation` — Quality checks, Copernicus vs FABDEM comparison, and report (`logs/validation_report.md`)

## Data Sources & Licences

- **Phnom Penh Boundary & OSM Roads/Waterways/Waterbodies:** OpenStreetMap Nominatim & Overpass API via OSMnx — **ODbL 1.0** (OSM drainage mapping may be incomplete or non-current).
- **Copernicus DEM GLO-30:** `data/phnom_penh/copernicus_glo30/` (from AWS Open Data COGs; EGM2008) — **Copernicus DEM Licence**.
- **FABDEM:** `data/phnom_penh/fabdem/` (optional bare-earth comparison; EGM2008) — **CC-BY 4.0**.
- **ESA WorldCover v200 (2021, 10 m):** GEE `ESA/WorldCover/v200` — **CC-BY 4.0** (land-cover classification, not direct imperviousness).
- **HydroSHEDS 15ACC (~460 m):** GEE `WWF/HydroSHEDS/15ACC` — **HydroSHEDS Licence** (coarse regional drainage context only).
- **CHIRPS Daily:** GEE `UCSB-CHG/CHIRPS/DAILY` — **Public Domain / CC0** (daily rainfall only; no sub-daily intensity).

## Outputs

- `data/boundaries/phnom_penh_boundary.gpkg`
- `data/raw/osm_roads.gpkg`, `osm_waterways.gpkg`, `osm_waterbodies.gpkg`
- `data/processed/copernicus_elevation_phnom_penh.tif`, `copernicus_slope_phnom_penh.tif`, `fabdem_elevation_phnom_penh.tif`, `fabdem_slope_phnom_penh.tif`
- `data/features/phnom_penh_road_features.gpkg`, `data/features/phnom_penh_road_features.csv`
- `metadata/data_sources.json`
- `logs/validation_report.md` & `logs/map_roads_fabdem_elevation.png`
