# Data Quality Report — Weather Station Data Pipeline

## Station Overview

| Field | Value |
|-------|-------|
| Station | Berlin Dahlem, Germany |
| Station ID | GM000003319 |
| Data range | 1876-01-01 to 2026-02-28 |
| NOAA reported datacoverage | 0.9963 |
| Source | NOAA GHCN-D (.dly flat file) |

---

## Row Counts Through the Pipeline

| Stage | Rows | Notes |
|-------|------|-------|
| Raw wide format | 6,545 | One row per measurement type per month |
| After melt | 202,895 | 6,545 x 31 VALUE columns |
| After dropping impossible dates | 199,201 | 3,694 phantom rows removed |
| After dropping missing readings | 199,051 | 150 genuine gaps removed |
| **Final clean dataset** | **199,051** | Ready for analysis |

---

## Missing Values

| Type | Count | % of post-melt rows | Notes |
|------|-------|---------------------|-------|
| Impossible dates (-9999) | 3,694 | 1.82% | Structural artifact — days that do not exist |
| Genuine missing readings (-9999) | 150 | 0.07% | Sensor gaps — consistent with datacoverage 0.9963 |
| **Total removed** | **3,844** | **1.89%** | |

---

## Statistical Outliers (3-Sigma Method)

| Element | Total readings | Outliers flagged | % flagged |
|---------|---------------|-----------------|-----------|
| TMAX | 54,640 | 16 | 0.03% |
| TMIN | 54,549 | 206 | 0.38% |
| PRCP | 54,604 | 1,086 | 1.99% |
| SNWD | 28,543 | 644 | 2.26% |
| TAVG | 10 | 10 | 100% |
| Other | ~6,705 | 0 | 0% |
| **Total** | **199,051** | **1,962** | **~1%** |

**Note on PRCP and SNWD:** High outlier rates reflect the skewed nature of precipitation and snow depth distributions, not a pipeline error. Most days have zero or low values, making the standard deviation small and flagging moderate events. See `methodology.md` for discussion.

**Note on TAVG:** Only 10 TAVG readings exist in the Berlin Dahlem dataset. All 10 were flagged — the 3-sigma method is unreliable with sample sizes this small.

---

## Value Distributions After Cleaning

### TMAX (Maximum Daily Temperature, °C)
| Statistic | Value |
|-----------|-------|
| Count | 54,640 |
| Mean | 13.3°C |
| Std | 9.0°C |
| Min | -16.4°C |
| 25th percentile | 6.0°C |
| Median | 13.3°C |
| 75th percentile | 20.5°C |
| Max | 37.9°C |

### TMIN (Minimum Daily Temperature, °C)
| Statistic | Value |
|-----------|-------|
| Count | 54,640 |
| Mean | 5.3°C |
| Std | 6.9°C |
| Min | -26.0°C |
| 25th percentile | 0.4°C |
| Median | 5.4°C |
| 75th percentile | 10.8°C |
| Max | 23.8°C |


---

## Data Quality Assessment

| Dimension | Rating | Notes |
|-----------|--------|-------|
| Completeness | Excellent | 0.07% genuine missing readings across 150 years |
| Consistency | Good | Unit conversion applied, sentinel values handled |
| Validity | Good | Impossible dates removed, outliers flagged |
| Accuracy | Good | Values within physically plausible ranges post-cleaning |
| Timeliness | Excellent | Data current to February 2026 |

---

## Known Limitations

1. **PRCP outlier detection** — The 3-sigma method over-flags precipitation due to right-skewed distribution. 1,086 of 1,962 flagged outliers are PRCP readings.

2. **TAVG sample size** — Only 10 TAVG readings exist in this dataset. Statistical analysis on TAVG is unreliable.

3. **Historical sensor accuracy** — Pre-20th century readings (1876–1900) may have lower accuracy due to older measurement technology. No adjustment was applied as this is outside the scope of this pipeline.

4. **Single station** — This pipeline covers one station. Results are not representative of the broader Berlin region.

---

*Report generated from Berlin Dahlem station data (GM000003319). Update TMIN statistics after final pipeline run.*
