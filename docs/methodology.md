# Methodology — Weather Station Data Pipeline

## Pipeline Design Philosophy

This pipeline uses two data formats deliberately — wide format for cleaning, long format for analysis. This is not a coincidence; it is a design decision based on what each format is actually good at.

**Wide format** keeps measurement types in separate columns. This is essential for cleaning because different measurements have different plausible ranges. A TMAX of 60 is a sensor error. A PRCP of 60 is perfectly valid heavy rainfall. In wide format, each measurement has its own column, so measurement-specific threshold rules can be applied explicitly.

**Long format** stacks all measurement types into one column with a shared value column. This enables one groupby operation to handle all measurement types simultaneously — the code stays the same regardless of how many measurement types exist. This is why long format suits outlier detection and time series analysis.

---

## Station Selection

Berlin Dahlem (GM000003319) was selected from 27 available Berlin-area stations. Selection criteria, in order of priority:

1. **Station clearly within Berlin** — eliminated stations outside the city boundary
2. **Active to present** — data must extend to 2026
3. **High data coverage** — NOAA datacoverage metric near 1.0
4. **Longest historical record** — more data produces more compelling time series and more reliable outlier detection

Berlin Dahlem satisfied all four criteria simultaneously: active since 1876, datacoverage of 0.9963, and the longest record of any Berlin station. Stations with higher apparent coverage but shorter records (e.g. HECKELBERG, 2006–2026) were rejected because short records reduce the analytical value of the dataset.

---

## Data Source Design Decision: API vs Flat File

Station metadata (name, coordinates, elevation) was retrieved via the NOAA CDO API. Daily weather measurements were downloaded as a flat file rather than retrieved via API.

**Reasoning:** NOAA's API imposes rate limits on requests. Fetching 150 years of daily measurements for multiple measurement types via API would require hundreds of paginated requests and risk hitting rate limits. The flat file pre-packages all measurements for a station into a single download — more efficient for bulk historical data. The API is well-suited for small targeted requests like metadata lookups.

---

## Pipeline Step Ordering

The order of steps is not arbitrary. Each step is positioned where it is because of which format suits which operation.

**Step 4 (cleaning) before Step 5 (melt):**
Sensor error detection and -9999 replacement happen in wide format because each measurement type has its own column, enabling measurement-specific rules.

**Step 5 (melt) before Step 6 (outlier detection):**
The 3-sigma method uses groupby("element") which requires the long format — measurement type must be a value in a column, not a column name itself.

**Impossible date removal after melt, before date construction:**
After melting, each row has an explicit day number. Impossible dates (e.g. February 30th) are identifiable by checking the day number against the month's actual length using calendar.monthrange(). pd.to_datetime() raises a ValueError if called before impossible dates are removed.

---

## Cleaning Decisions

### -9999 Handling
NOAA uses -9999 as a sentinel value for two distinct cases:

- **Impossible dates:** NOAA stores 31 VALUE columns per row regardless of month length. Days that do not exist (e.g. February 30th) are stored as -9999. These are structural artifacts — not missing readings. Response: drop the row entirely after melting.

- **Genuine missing readings:** Days where the sensor did not record a value. Response: replace with NaN so pandas treats them correctly as missing in all subsequent operations.

**Judgment call documented:** treating these two cases identically (replacing all -9999 with NaN) would inflate the missing reading count and leave phantom rows for impossible dates. Distinguishing them produces a cleaner dataset.

### Unit Conversion
NOAA stores temperature values in tenths of degrees Celsius to avoid decimal points in a fixed-width integer format. TMAX and TMIN were divided by 10 after melting. PRCP was stored in tenths of millimetres and also divided by 10. SNOW and SNWD required no conversion.

### Outlier Detection Method
The 3-sigma method was chosen for its simplicity and interpretability. A value is flagged if it is more than 3 standard deviations from the mean for its measurement type. Means and standard deviations are calculated per measurement type using groupby("element") with transform — not agg — so the statistic is broadcast back to every original row for row-by-row comparison.

**Known limitation:** The 3-sigma method assumes normally distributed data. Precipitation is heavily right-skewed (most days have zero or low rainfall), which causes the method to flag moderate rainfall events more aggressively than it should. The 1,086 PRCP outliers flagged (out of 1,962 total) reflect this limitation. A more robust approach would apply a log transformation to PRCP values before outlier detection. This is documented as a known limitation rather than fixed, to keep the pipeline scope appropriate for a weekend sprint.

**Flagging vs dropping:** Outliers are retained in the dataset with an is_outlier boolean column. This preserves the data for anyone who wants to make their own judgment about handling flagged values, and allows the time series visualisation to highlight anomalies rather than silently remove them.

---

## Format of Processed Output

The processed dataset is saved as a CSV to `data/processed/`. Each row represents one daily measurement for one measurement type at Berlin Dahlem. Columns include the original identifiers, station metadata, reconstructed date, cleaned value in real units, and the outlier flag.

See `docs/data_dictionary.md` for full column definitions.
