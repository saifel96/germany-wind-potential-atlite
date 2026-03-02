# Germany Wind Power Potential Analysis with Atlite

A geospatial wind energy analysis pipeline for Germany using ERA5 reanalysis data, land eligibility screening, and wind power simulation.

---

## Overview

This project estimates the **technical onshore wind power potential** in Germany and simulates **wind power production** for January 2026. It combines multiple geospatial datasets to identify eligible land areas and computes time-series power output using the Vestas V90 3MW turbine model.

> **Note:** Results represent *technical potential* under the chosen land-use constraints — not currently installed or planned capacity. Real-world deployable capacity is significantly lower due to permitting, grid, and socio-economic constraints.

---

## Workflow

```
ERA5 Climate Data  ──┐
CORINE Land Cover  ──┼──► Land Eligibility  ──► Availability Matrix  ──► Wind Power Simulation
Natura2000 Zones   ──┘        Analysis
GEBCO Elevation
Country Boundaries
```

1. **Data Loading** – Import elevation (GEBCO), land cover (CORINE), protected areas (Natura2000), and country boundaries.
2. **Land Eligibility Analysis** – Build an exclusion container that:
   - Excludes Natura2000 protected areas
   - Excludes urban/artificial land use (CORINE codes 1–6) with an 800 m buffer
   - Retains only suitable land types (CORINE codes 12, 13, 18–21)
3. **Availability Matrix** – Map eligible cells onto the ERA5 cutout grid for Germany.
4. **Capacity Estimation** – Assume 2 MW/km² power density to compute total installable capacity (GW).
5. **Wind Power Simulation** – Use `atlite` to generate hourly wind power time-series for January 2026.
6. **Capacity Factor Analysis** – Compute mean and peak capacity factors.

---

## Data Sources

| Dataset | Description | Format |
|---|---|---|
| `gebco_2025_2D_DE.nc` | GEBCO 2025 – Sea floor & land elevation for Germany | NetCDF |
| `U2018_CLC2018_V2020_20u1.tif` | CORINE Land Cover 2018 (EU) | GeoTIFF |
| `Natura2000_end2024.gpkg` | Natura2000 protected areas (EU, end of 2024) | GeoPackage |
| `country_shapes.geojson` | Country boundary polygons | GeoJSON |
| `germany-januar-26.nc` | ERA5 cutout for Germany, January 2026 | NetCDF (atlite) |

---

## Requirements

Install dependencies via pip:

```bash
pip install atlite rasterio geopandas xarray numpy matplotlib
```

> **Note:** `atlite` requires a valid **CDS API key** to download ERA5 data via `cutout.prepare()`. Set up your key at [https://cds.climate.copernicus.eu](https://cds.climate.copernicus.eu).

---

## Usage

Open and run `main.ipynb` sequentially:

```bash
jupyter notebook main.ipynb
```

The ERA5 cutout download step (`cutout.prepare()`) is commented out since the data file already exists locally. Uncomment it if you need to re-download.

---

## Key Parameters

| Parameter | Value | Description |
|---|---|---|
| Longitude extent | 5.5° – 15.5° E | ERA5 cutout bounds |
| Latitude extent | 47.0° – 55.5° N | ERA5 cutout bounds |
| Time period | January 2026 | Wind simulation period |
| Turbine model | Vestas V90 3MW | Power curve used |
| Power density | 2 MW/km² | Conservative estimate reflecting turbine spacing and spatial constraints |
| Exclusion buffer | 800 m | Around urban CORINE codes |
| CRS (exclusion) | EPSG:3035 | EU projected CRS, 100 m resolution |

---

## Project Structure

```
GermanyAtlite/
├── main.ipynb              # Main analysis notebook
├── README.md               # This file
└── data/
    ├── country_shapes.geojson
    ├── gebco_2025_2D_DE.nc
    ├── germany-januar-26.nc
    ├── Natura2000_end2024.gpkg
    └── U2018_CLC2018_V2020_20u1.tif
```

---

## Key Findings

| Metric | Value |
|---|---|
| Total installable onshore capacity | ~211 GW |
| Mean capacity factor (Jan 2026) | ~19.6% |
| Peak capacity factor (Jan 2026) | ~79% |

The simulated production reflects realistic wind variability, with a mean capacity factor consistent with typical onshore German sites. The January time-series captures multiple storm events characteristic of North European winter conditions.

### Eligible Land Area (Natura2000 + CORINE exclusions)
![Eligible Area](results/ElgArea.png)

### Availability Matrix on ERA5 Grid
![Availability Area](results/Avail_Area.png)

### Simulated Wind Power Production (Jan 2026)
![Simulation Results](results/SimulationErgebnisse.png)

---

## Limitations

This analysis estimates **technical potential only**. The following real-world constraints are not modelled:

- No grid infrastructure or transmission constraints
- No turbine wake losses or spacing optimization
- No permitting or social acceptance constraints
- Static land-use snapshot (CORINE 2018) — does not reflect recent land-use changes
- ERA5 reanalysis data has ~30 km spatial resolution — local topographic effects are smoothed
