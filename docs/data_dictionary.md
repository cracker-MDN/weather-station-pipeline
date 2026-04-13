## Data Dictionary — Weather Station Data Pipeline

## Project Overview
Source: NOAA Global Historical Climatology Network Daily (GHCN-D)
Station: Berlin Dahlem, Germany (GM000003319)
Data range: 1876-01-01 to present
File format: Fixed-width flat file (.dly)

---

## Station Metadata
Retrieved via NOAA CDO API (v2/stations endpoint)

| Field         | Type    | Description                              |
|---------------|---------|------------------------------------------|
| id            | string  | Unique station identifier (GHCND:GM000003319) |
| name          | string  | Station name (BERLIN DAHLEM, GM)         |
| latitude      | float   | Latitude in decimal degrees (52.4639)    |
| longitude     | float   | Longitude in decimal degrees (13.3017)   |
| elevation     | float   | Elevation in meters (51m)                |
| elevationUnit | string  | Unit of elevation measurement            |
| datacoverage  | float   | Proportion of days with valid data (0–1) |
| mindate       | date    | First available date of record           |
| maxdate       | date    | Last available date of record            |

---

## Raw Flat File Structure (.dly)
Each row = one measurement type, one month, one station.
The 31 daily values are spread across 31 VALUE columns (wide format).
File is fixed-width — columns are defined by character position, not delimiters.

| Variable  | Characters | Type    | Description                              |
|-----------|------------|---------|------------------------------------------|
| ID        | 1–11       | string  | Station identifier                       |
| YEAR      | 12–15      | integer | Year of record                           |
| MONTH     | 16–17      | integer | Month of record (1–12)                   |
| ELEMENT   | 18–21      | string  | Measurement type (see Elements table)    |
| VALUE1    | 22–26      | integer | Day 1 reading (see units below)          |
| MFLAG1    | 27         | string  | Measurement flag for Day 1               |
| QFLAG1    | 28         | string  | Quality flag for Day 1                   |
| SFLAG1    | 29         | string  | Source flag for Day 1                    |
| VALUE2    | 30–34      | integer | Day 2 reading                            |
| ...       | ...        | ...     | Pattern repeats for days 3–31            |
| VALUE31   | 262–266    | integer | Day 31 reading                           |

---

## Measurement Elements (ELEMENT field)

| Code | Description                  | Units         | Stored as       |
|------|------------------------------|---------------|-----------------|
| TMAX | Maximum daily temperature    | °C            | Tenths of °C    |
| TMIN | Minimum daily temperature    | °C            | Tenths of °C    |
| PRCP | Total daily precipitation    | mm            | Tenths of mm    |
| SNOW | Daily snowfall               | mm            | mm              |
| SNWD | Snow depth                   | mm            | mm              |

---

## Units and Conversion

| Element   | Stored value | Divide by | Real value example        |
|-----------|-------------|-----------|---------------------------|
| TMAX/TMIN | 35          | 10        | 3.5°C                     |
| TMAX/TMIN | -9999       | —         | Missing (do not convert)  |
| PRCP      | 90          | 10        | 9.0mm                     |

---

## Missing Values
Missing readings are stored as `-9999` throughout the raw file.
pandas will NOT detect these as NaN automatically — they must be replaced explicitly during cleaning.
```python
# Replacing missing value sentinel during cleaning
df['value'] = df['value'].replace(-9999, pd.NA)
```

---

## Flags

### Measurement Flag (MFLAG)
Indicates how the value was collected.

| Value | Meaning                                      |
|-------|----------------------------------------------|
| blank | No measurement flag                          |
| B     | Precipitation total from multiple days       |
| D     | Precipitation total from 12-hour periods     |
| H     | Represents highest or lowest hourly value    |
| K     | Converted from knots                         |
| L     | Temperature appears to be lagged             |
| O     | Converted from oktas                         |
| P     | Missing presumed zero                        |
| T     | Trace of precipitation, snowfall, or depth   |

### Quality Flag (QFLAG)
Indicates whether the value passed NOAA quality checks.

| Value | Meaning                                      |
|-------|----------------------------------------------|
| blank | No quality flag — passed all checks          |
| D     | Failed duplicate check                       |
| G     | Failed gap check                             |
| I     | Failed internal consistency check            |
| K     | Failed streak/frequent-value check           |
| L     | Failed check on length of multiday period    |
| M     | Failed mega-consistency check                |
| N     | Failed naught check                          |
| O     | Failed climatological outlier check          |
| R     | Failed lagged range check                    |
| S     | Failed spatial consistency check             |
| T     | Failed temporal consistency check            |
| W     | Temperature too warm for snow                |
| X     | Failed bounds check                          |

### Source Flag (SFLAG)
Indicates which agency provided the data.

| Value | Meaning                                      |
|-------|----------------------------------------------|
| I     | International collection (most common for GM)|
| N     | NCDC managed collection                      |
| W     | WBAN (US Weather Bureau)                     |
| blank | No source flag                               |

---

## Processed Data Structure
After cleaning and melting, the processed dataset has this structure:

| Column      | Type     | Description                              |
|-------------|----------|------------------------------------------|
| station_id  | string   | Station identifier                       |
| station_name| string   | Human-readable station name              |
| latitude    | float    | Station latitude                         |
| longitude   | float    | Station longitude                        |
| elevation   | float    | Station elevation in metres              |
| date        | datetime | Full date (reconstructed from YEAR/MONTH/day) |
| measurement | string   | Element type (TMAX, TMIN, PRCP, SNOW...) |
| value       | float    | Cleaned measurement value in real units  |
| is_outlier  | boolean  | True if value flagged by 3-sigma test    |