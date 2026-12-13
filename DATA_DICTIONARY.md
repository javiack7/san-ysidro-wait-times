# Data Dictionary

All files are in `border_project/`. Times are local Pacific time. Wait times are northbound (entering the U.S.) at the San Ysidro Port of Entry.

## raw_waits.csv (CBP Border Wait Times API)

One row per date, hour and lane. 49,905 rows, Oct 17, 2025 to Dec 11, 2026.

| Column | Type | Description |
|---|---|---|
| `date` | date | Calendar date (YYYY-MM-DD) |
| `hour` | integer 0–23 | Hour of day the wait was reported |
| `mode` | text | `Vehicle` (passenger vehicles) or `Pedestrian` |
| `lane` | text | `General` (standard lanes), `SENTRI` (trusted-traveler fast lanes, vehicles only) or `Ready` (lanes for RFID-enabled documents) |
| `wait_min` | number | Reported wait in minutes to reach the primary inspection booth |

## weather_hourly.csv (Open-Meteo historical weather API)

One row per hour for San Ysidro (32.54 N, 117.03 W).

| Column | Type | Description |
|---|---|---|
| `time` | datetime | Date and hour |
| `temperature_c` | number | Air temperature at 2 m, degrees Celsius |
| `precip_mm` | number | Precipitation in that hour, millimeters |

## model_data.csv (cleaned and merged dataset)

`raw_waits.csv` after cleaning (readings over 600 minutes removed as data errors, duplicates removed), joined with weather by date and hour, plus constructed features.

| Column | Type | Description |
|---|---|---|
| `date`, `hour`, `mode`, `lane`, `wait_min` | | Same as raw_waits.csv |
| `temperature_c`, `precip_mm` | number | Weather for that date and hour (missing hours filled with the median temperature and 0 mm) |
| `rain` | 0/1 | 1 if any precipitation fell that hour |
| `weekday` | text | Day name (Monday–Sunday) |
| `weekday_num` | integer 0–6 | 0 = Monday, 6 = Sunday |
| `month` | integer 1–12 | Calendar month |
| `is_weekend` | 0/1 | 1 on Saturday or Sunday |
| `us_holiday` | 0/1 | 1 on a U.S. federal holiday (Python `holidays` library) |
| `mx_holiday` | 0/1 | 1 on a Mexican official holiday (Python `holidays` library) |
| `payday` | 0/1 | 1 on Mexican paydays (“quincena”): the 15th and the last day of the month |
| `world_cup` | 0/1 | 1 during the FIFA World Cup 2026, June 11 – July 19, 2026 |

## Result tables

| File | Contents |
|---|---|
| `heatmap_weekday_hour.csv` | Average general-lane vehicle wait (minutes) by weekday and hour |
| `lane_summary.csv` | Mean, median and max wait by mode and lane |
| `monthly_trend.csv` | Average general-lane wait by month |
| `special_day_effects.csv` | Average wait on flagged vs. other days (weekend, holidays, payday, World Cup, rain) |
| `regression_results.csv` | MAE and R² for each regression model on the test period |
| `feature_importance.csv` | Random forest feature importance |
| `classification_results.csv` | Accuracy, precision, recall and confusion-matrix counts for “wait over 60 minutes” |
| `cluster_summary.csv`, `cluster_weekday_mix.csv` | K-means day clusters: size, average wait, weekday mix |
| `best_time_to_cross.csv` | Best hour between 5 and 9 am and worst hour, by weekday |
