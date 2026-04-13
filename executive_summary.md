# Executive Summary — Weather Station Data Pipeline

## What This Project Does

This pipeline ingests 150 years of daily weather data from Berlin Dahlem, Germany — one of NOAA's oldest and most complete European weather stations — and transforms it from a raw fixed-width flat file into a clean, analysis-ready long-format dataset. The pipeline handles missing value detection, impossible date removal, unit conversion, and statistical outlier flagging.

## Data Source

**NOAA Global Historical Climatology Network Daily (GHCN-D)**
- Station: Berlin Dahlem, Germany (GM000003319)
- Data range: 1876-01-01 to 2026-02-28
- Raw format: Fixed-width flat file (.dly) — one row per measurement type per month
- Metadata: Retrieved via NOAA CDO API (v2/stations endpoint)

## Pipeline Summary

Raw data arrives in wide format — 31 daily value columns spread across each row. The pipeline reshapes this into long format (one row per measurement per day) to enable clean time series analysis. Two formats are used deliberately: wide format for measurement-specific cleaning, long format for generic aggregation and outlier detection.

## Key Numbers

| Metric | Value |
|--------|-------|
| Raw rows (wide format) | 6,545 |
| Rows after melt | 202,895 |
| Impossible date rows dropped | 3,694 |
| Genuine missing readings dropped | 150 |
| Final clean rows | 199,051 |
| Statistical outliers flagged | 1,962 (~1%) |
| Years of data | 150 |
| Measurement types | TMAX, TMIN, PRCP, SNOW, SNWD, TAVG |

## Cleaning Decisions

Three cleaning operations were applied, in order:

1. **-9999 sentinel replacement** — NOAA uses -9999 for both impossible dates (e.g. February 30th) and genuine missing readings. These were distinguished and handled separately: impossible dates were dropped entirely, genuine missing readings were replaced with NaN.

2. **Unit conversion** — NOAA stores temperatures in tenths of degrees Celsius. TMAX and TMIN values were divided by 10 to produce real-world values (e.g. 35 → 3.5°C).

3. **Statistical outlier flagging** — The 3-sigma method was applied per measurement type using groupby and transform. Flagged values are retained as an `is_outlier` column rather than dropped.

## Known Limitation

The 3-sigma method assumes normally distributed data. Precipitation is heavily right-skewed — most days have zero or low rainfall — so the method flags moderate rainfall events more aggressively than it should. This is a documented limitation of the approach, not a pipeline error. Future improvement: log-transform PRCP values before outlier detection.

## Station Selection Rationale

Berlin Dahlem was selected from 27 available Berlin-area stations for three reasons: longest historical record (1876), near-perfect data coverage (0.9963), and status as an active station with data to 2026. A longer record produces a more compelling time series and provides more data for outlier detection to work reliably.
