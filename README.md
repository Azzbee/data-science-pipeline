# Data Science Pipeline

A multi-stage data pipeline project that ingests, cleans, combines, and visualizes heterogeneous climate and environmental datasets. The project is implemented as a Jupyter notebook with Python 3.

## Overview

The pipeline is general-purpose by design: it discovers and loads any CSV or Excel files found in a target directory, normalizes date columns, and concatenates everything into a single combined dataset. That framework is then applied to two specific real-world datasets: Berkeley Earth country-level temperature anomaly records and NASA MODIS satellite wildfire data.

## Data Sources

- **Berkeley Earth temperature trends** - Monthly TAVG, TMAX, and TMIN anomaly files in fixed-width plain-text format. Afghanistan is used as the primary worked example, producing 5,533 combined records across the three series.
- **MODIS wildfire data** - Per-country yearly CSV archives spanning 2000 to 2023, from NASA's Fire Information for Resource Management System (FIRMS). The pipeline identified 4,868 individual country-year files across 24 yearly archives.
- **World Bank Climate Portal exports** - An ERA5 monthly relative humidity time series (1950-2023) and an SSP2-4.5 population density projection (2010-2100), both in Excel format.
- **NASA Earthdata (EDSC) collection exports** - CSV metadata exports for satellite products including MODIS land cover (MCD12Q1) and vegetation continuous fields (MOD44B).

## Pipeline Stages

### Stage 1: File Discovery and Ingestion
A recursive directory walker identifies all `.csv` and `.xlsx` files under a configurable base directory, with the option to exclude specific files (e.g., `earthquakes.csv`, `eruptions.csv`). Each file is read into a pandas DataFrame using `read_csv` or `read_excel`, and a `Source_File` column is appended to track data provenance.

### Stage 2: Date Normalization
Any column whose name contains `date` or `time` is parsed with `pd.to_datetime`. Parsing failures are caught and reported without halting the run.

### Stage 3: Combination and Export
All DataFrames are concatenated with `pd.concat(..., ignore_index=True)` and written to `combined_dataset.csv`.

### Stage 4: Berkeley Earth Temperature Analysis
A dedicated loader parses the Berkeley Earth fixed-width trend files, skipping comment lines beginning with `%`. It produces a DataFrame with columns `Year`, `Month`, `Anomaly`, `Uncertainty`, `Observations`, and `Data_Type`. The TAVG, TMAX, and TMIN series are merged and plotted as temperature anomaly trends over time. Results are exported to `afghanistan_temperature_trends.csv`.

### Stage 5: MODIS Fire Data Enumeration
Fire data files are enumerated across all 24 yearly archives (2000-2023). A full index of file paths is saved to `fire_data_file_paths.csv` for downstream processing.

### Stage 6: Visualization
- **Matplotlib** - Static line charts of temperature anomaly trends over time
- **Plotly** - Interactive choropleth world maps and 3D globe visualizations for geographic exploration of climate and fire data

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and merging |
| `numpy` | Numerical operations |
| `matplotlib` | Static trend line charts |
| `seaborn` | Statistical scatter plots |
| `plotly` | Interactive choropleth maps and 3D globes |
| `xarray` / `netCDF4` / `h5netcdf` | NetCDF climate file support |
| `openpyxl` | Excel file reading |
| `pycountry` | Country code normalization |

## Output Files

- `combined_dataset.csv` - All ingested data concatenated into a single file with source tracking
- `afghanistan_temperature_trends.csv` - Cleaned Berkeley Earth temperature anomaly records for Afghanistan
- `fire_data_file_paths.csv` - Index of all discovered MODIS fire data files

## Requirements

```
pip install pandas numpy matplotlib seaborn plotly openpyxl pycountry xarray netCDF4 h5netcdf
```

## Running the Notebook

Open `Project Data Science Pipeline_.ipynb` in JupyterLab or VS Code. Update the directory path variables at the top of each section to point to your local copies of the data files before executing cells. The pipeline handles missing optional files (such as a separate precipitation CSV) gracefully.
