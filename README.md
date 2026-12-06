# Agricultural Moisture Management Zones Mapping (NDWI / Sentinel-2)

A reproducible R geospatial workflow for delineating **agricultural moisture management zones** at the parcel level using Sentinel-2 spectral indices (NDWI). Although demonstrated with the Normalized Difference Water Index (NDWI), this pipeline is modular and can be directly adapted to other vegetation and soil indices (e.g., NDVI, NDRE, EVI, MSAVI) for precision agriculture and environmental monitoring.

## 📋 Workflow Overview

1. **Data Ingestion & CRS Alignment:** Reads multi-band or single-band GeoTIFF rasters (`terra`) and vector parcel boundaries in `.kml` or `.shp` format (`sf` / `SpatVector`).
2. **Spatial Masking & Smoothing:** Clips the index to the agricultural plot and applies a focal moving-window filter to suppress pixel-level noise and delineate homogeneous management zones.
3. **Thematic Cartography:** Generates publication-ready quantile zone maps using perceptually uniform color palettes (`pals`) and `tmap`.

## 🛠️ Repository Structure

```text
├── data/               # Input raster (.tif) and field boundary (.kml) files
├── scripts/            # Reproducible R processing scripts
│   └── 01_ndwi_management_zones.R
├── outputs/            # Exported high-resolution maps (.png)
└── README.md           # Project documentation
```

## 🚀 Prerequisites & Usage

Install the required R packages before running the script:

```r
install.packages(c("terra", "sf", "pals", "tmap"))
```

1. Clone this repository and open the project folder in **RStudio**.
2. Place your target raster (`.tif`) and plot boundary (`.kml`) inside the `data/` directory.
3. Run `scripts/01_ndwi_management_zones.R` to generate and export the management zone map to `outputs/`.

## ✍️ Author

**Inácio Samuel Cuna**  
Agricultural Engineer | Geoprocessing & Precision Agriculture  
