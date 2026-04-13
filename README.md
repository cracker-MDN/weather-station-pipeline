# Weather Station Data Pipeline

A data pipeline built on 150 years of historical weather data from the NOAA Global Historical Climatology Network (GHCN-D). The pipeline ingests raw fixed-width flat files and station metadata from the NOAA API, cleans sensor errors and missing readings, reshapes from wide daily format to long format for time series analysis, and flags statistical outliers using the 3-sigma method.

**Station:** Berlin Dahlem, Germany (GM000003319)
**Data range:** 1876–2026 (150 years)
**Final dataset:** 199,051 clean daily measurements

---

## Project Context

This is Project 3 of 6 in a structured data analytics portfolio built around a DataCamp learning track. It demonstrates skills from:
- Importing Data in Python (Parts 1 & 2)
- Cleaning Data in Python
- Joining Data with pandas

---

## Project Structure

```
weather-station-pipeline/
├── data/
│   ├── raw/          ← downloaded NOAA .dly file (gitignored)
│   └── processed/    ← cleaned long-format output (gitignored)
├── docs/
│   ├── data_dictionary.md
│   ├── data_quality_report.md
│   ├── cleaning_log.md
│   └── methodology.md
├── config/
│   └── api_keys_template.json
├── notebooks/
│   └── weather_pipeline.ipynb
├── outputs/
│   └── berlin_dahlem_tmax_timeseries.png
├── README.md
├── executive_summary.md
├── .gitignore
└── requirements.txt
```

---

## How to Run

**1. Get a NOAA API token**
Request a free token at: https://www.ncdc.noaa.gov/cdo-web/token

**2. Add your token**
Copy `config/api_keys_template.json` to `config/api_keys.json` and add your token:
```json
{
  "noaa_api_token": "your_token_here"
}
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Run the notebook**
Open `notebooks/weather_pipeline.ipynb` and run all cells in order.

Raw data will download to `data/raw/` and processed output will save to `data/processed/`.

---

## Pipeline Steps

| Step | Action | Format |
|------|--------|--------|
| 1 | Download NOAA .dly flat file | — |
| 2 | Fetch station metadata from NOAA API | — |
| 3 | Merge metadata onto weather data | Wide |
| 4 | Clean sensor errors and missing values | Wide |
| 5 | Melt wide to long format | → Long |
| 6 | Flag statistical outliers (3-sigma) | Long |

---

## Key Findings

- **150 years** of daily weather data from Berlin Dahlem (1876–2026)
- **3,694 impossible date rows** dropped (February 30th etc. — structural artifact of NOAA's wide format)
- **150 genuine missing readings** replaced with NaN and dropped — consistent with NOAA's reported datacoverage of 0.9963
- **1,962 statistical outliers** flagged using the 3-sigma method (~1% of all readings)
- Coldest flagged TMAX: -16.4°C — extremely cold daily highs in 19th century Berlin winters
- PRCP outlier detection noted as less reliable due to skewed distribution (see methodology)

---

## Visualisation

![Berlin Dahlem TMAX Time Series](outputs/berlin_dahlem_tmax_timeseries.png)

Daily maximum temperature (TMAX) for Berlin Dahlem, 1876–2026. Blue points show normal readings. Red points highlight statistical outliers flagged by the 3-sigma method. The seasonal pattern is clearly visible across 150 years, with outliers concentrated below the main cloud — extremely cold daily highs in 19th century Berlin winters.

---

## Documentation

- [`docs/methodology.md`](docs/methodology.md) — pipeline design decisions and reasoning
- [`docs/cleaning_log.md`](docs/cleaning_log.md) — what was found, understood, fixed, and verified
- [`docs/data_quality_report.md`](docs/data_quality_report.md) — quantitative summary of data quality
- [`docs/data_dictionary.md`](docs/data_dictionary.md) — field definitions, units, flags

---

## Dependencies

See `requirements.txt`. Key libraries: `pandas`, `requests`, `matplotlib`, `numpy`.
