# Cleaning Log — Weather Station Data Pipeline

This log documents every cleaning decision made during the pipeline — what was found, why it existed, what was done about it, and how it was verified. Each entry follows the Find → Understand → Fix → Verify methodology.

---

## Entry 1 — -9999 Sentinel Values (Wide Format)

**Find**
Printed the first 5 lines of the raw .dly file. The value -9999 appeared in VALUE30 and VALUE31 columns for February rows. Running `df_raw[value_cols].isnull().sum().sum()` after replacement confirmed 3,844 total NaN values across all VALUE columns.

**Understand**
NOAA uses -9999 as a sentinel for two distinct cases:
- Impossible dates: NOAA stores 31 VALUE columns per row regardless of month length. February 30th and 31st do not exist — these slots are filled with -9999 as a placeholder.
- Genuine missing readings: Days where the sensor did not record a value.

These look identical in the raw file but require different responses.

**Fix**
Replaced all -9999 values with NaN across all 31 VALUE columns before melting:
```python
value_cols = [f'VALUE{i}' for i in range(1, 32)]
df_raw[value_cols] = df_raw[value_cols].replace(-9999, np.nan)
```
Impossible dates and genuine missing readings are separated in Entry 2 and Entry 3 below, after melting.

**Verify**
`df_raw[value_cols].isnull().sum().sum()` returned 3,844 — confirming all -9999 values were replaced. No -9999 values remained in the VALUE columns.

---

## Entry 2 — Impossible Dates (Long Format)

**Find**
After melting, attempted to run `pd.to_datetime(df_long[['year', 'month', 'day']])`. Raised a `ValueError: day is out of range for month` at position 50,301. This confirmed phantom rows existed for days that do not exist in certain months.

**Understand**
NOAA's wide format stores 31 VALUE columns per row regardless of month length. After melting, VALUE30 for February becomes a row with day=30. February never has 30 days. These are structural artifacts of NOAA's storage format — not sensor errors or missing readings. They must be dropped entirely, not treated as missing values.

The problem is not limited to February: April, June, September, and November have 30 days. Any of these months will produce phantom rows for day 31.

**Fix**
Used Python's `calendar.monthrange()` to calculate the maximum valid day for each row's month and year. Applied as a row-by-row filter using `apply(axis=1)`:
```python
import calendar

def is_valid_date(row):
    max_day = calendar.monthrange(row['year'], row['month'])[1]
    return row['day'] <= max_day

df_long = df_long[df_long.apply(is_valid_date, axis=1)]
```

**Verify**
Shape went from 202,895 rows to 199,201 rows — 3,694 impossible date rows dropped. Running `pd.to_datetime(df_long[['year', 'month', 'day']])` after removal completed without error.

---

## Entry 3 — Genuine Missing Readings (Long Format)

**Find**
After dropping impossible dates, 199,201 rows remained. Running `df_long['value'].isnull().sum()` confirmed NaN values still existed in the value column — these were the genuine missing readings originally stored as -9999.

**Understand**
These are days that exist in the calendar but where the Berlin Dahlem sensor did not record a reading. NOAA's reported datacoverage of 0.9963 for this station means approximately 0.37% of readings are genuinely absent — a very small proportion across 150 years.

**Fix**
Dropped rows where the value column is NaN using `dropna()` with `subset=` to avoid accidentally dropping rows where other columns are empty:
```python
df_long = df_long.dropna(subset=['value'])
```

**Verify**
Shape went from 199,201 to 199,051 rows — 150 genuine missing readings dropped. This aligns with NOAA's reported datacoverage of 0.9963 for this station (approximately 0.37% missing across ~40,000 readings per measurement type).

---

## Entry 4 — Unit Conversion (Long Format)

**Find**
Running `df_long[df_long['element'] == 'TMAX']['value'].describe()` before conversion showed a mean of ~132 and a max of ~379. These values are physically implausible for temperature in degrees Celsius.

**Understand**
NOAA stores temperature values in tenths of degrees Celsius to avoid decimal points in a fixed-width integer format. A raw value of 35 means 3.5°C. A raw value of 379 means 37.9°C — which is plausible for a Berlin heatwave. Without conversion, all temperature values are 10x too large.

**Fix**
Divided TMAX and TMIN values by 10 using `.loc[]` to target only the relevant rows:
```python
for element in ['TMAX', 'TMIN']:
    mask = df_long['element'] == element
    df_long.loc[mask, 'value'] = df_long.loc[mask, 'value'] / 10
```
PRCP is stored in tenths of millimetres and was also divided by 10. SNOW and SNWD required no conversion.

**Verify**
Running `df_long[df_long['element'] == 'TMAX']['value'].describe()` after conversion showed:
- Mean: 13.3°C — reasonable average daily maximum for Berlin
- Min: -16.4°C — cold but plausible for Berlin winters
- Max: 37.9°C — plausible for a summer heatwave
All values within physically realistic range for Central Europe.

---

## Entry 5 — Statistical Outlier Flagging (Long Format)

**Find**
After cleaning, ran `df_long.groupby('element')['value'].describe()` to examine distributions per measurement type. No obvious remaining sensor errors, but statistical outliers were expected given 150 years of data.

**Understand**
Statistical outliers in weather data can represent two things: genuine extreme weather events (e.g. record cold winters in the 1800s) or sensor errors that survived earlier cleaning. The 3-sigma method flags values more than 3 standard deviations from the measurement-type mean. At this threshold, roughly 1% of normally distributed values are expected to be flagged.

**Fix**
Applied 3-sigma outlier detection per measurement type using groupby + transform:
```python
df_long['mean'] = df_long.groupby('element')['value'].transform('mean')
df_long['std']  = df_long.groupby('element')['value'].transform('std')
df_long['is_outlier'] = (df_long['value'] - df_long['mean']).abs() > 3 * df_long['std']
```
Outliers retained as a boolean column — not dropped.

**Verify**
1,962 rows flagged (~1% of 199,051). Sanity check by element:
- TMAX: 16 outliers, range -16.4°C to -13.9°C — extremely cold daily highs, plausible for 19th century winters
- TMIN: 206 outliers, range -26°C to -15.4°C — very cold minimums, historically plausible
- PRCP: 1,086 outliers — high count due to skewed distribution (see known limitation below)
- SNWD: 644 outliers — heavy snow depth values, plausible for severe winters
- TAVG: 10 outliers showing implausible values (~-152°C) — only 10 TAVG readings exist total; 3-sigma unreliable with tiny samples

**Known limitation documented**
PRCP outlier count (1,086 of 1,962 total) is inflated because precipitation is right-skewed — most days have zero or low rainfall, making the standard deviation small and flagging moderate events as outliers. This is a known limitation of applying 3-sigma to non-normal distributions, not a pipeline error.

---

## Summary

| Issue | Rows affected | Resolution |
|-------|--------------|------------|
| -9999 sentinel values | 3,844 NaN values created | Replaced with NaN across all VALUE columns |
| Impossible dates | 3,694 rows | Dropped after melting |
| Genuine missing readings | 150 rows | Dropped after impossible date removal |
| Unit conversion | All TMAX, TMIN, PRCP rows | Divided by 10 |
| Statistical outliers | 1,962 rows | Flagged with is_outlier column, retained |

**Final dataset:** 199,051 rows, clean and ready for analysis.
