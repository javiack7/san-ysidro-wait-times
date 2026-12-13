# Predicting San Ysidro Border Wait Times

Final course project for **GSBA 594 – AI & Machine Learning in Business Analytics** (University of San Diego, Fall 2026), by Javier Ackerman.

## The problem

San Ysidro is the busiest land border crossing in the Western Hemisphere, with about 70,000 northbound vehicle passengers and 20,000 northbound pedestrians a day ([GSA](https://origin-www.gsa.gov/system/files/Overarching%20San%20Ysidro%20Fact%20Sheet%20-%20Dec%2011%202019.pdf)). A SANDAG study found that border delays cost the California–Baja California region $3.4 billion in lost economic output and 88,000 jobs ([SANDAG](https://www.sandag.org/news/new-sandag-report-finds-border-delays-caused-3-billion-drop-in-ecnomy-2021-02-26)).

**Business question:** can we predict northbound wait times well enough to tell commuters when to cross, and what drives the delays?

**Stakeholders:** daily commuters, San Diego employers that depend on cross-border workers, cross-border retailers, U.S. Customs and Border Protection (CBP) and regional planners.

## Data sources

| Source | What it gives | How it was collected |
|---|---|---|
| [CBP Border Wait Times](https://bwt.cbp.gov) | Hourly northbound wait (minutes) for vehicle General, SENTRI and Ready lanes and pedestrian General and Ready lanes, San Ysidro (port 250401) | One request per day to the public API behind the site, Oct 17, 2025 to Dec 11, 2026 (421 days) |
| [Open-Meteo historical weather API](https://open-meteo.com) | Hourly temperature and precipitation for San Ysidro | One API request for the same date range |
| Python [`holidays`](https://pypi.org/project/holidays/) library | U.S. and Mexican official holidays | Built into the code |
| FIFA World Cup 2026 dates | June 11 – July 19, 2026 | Entered as a date range |

See [DATA_DICTIONARY.md](DATA_DICTIONARY.md) for every column.

## Methods

1. **Cleaning and feature construction:** dropped readings over 600 minutes (data errors), removed duplicates, joined weather by date and hour, built calendar features (hour, weekday, month, weekend, U.S./Mexican holidays, Mexican paydays on the 15th and month-end, World Cup).
2. **Exploratory analysis:** weekday × hour heatmap, lane comparison, monthly trend, effect of special days and rain.
3. **Regression:** predict wait minutes (baseline, linear regression, random forest), time-based 80/20 split.
4. **Classification:** will the wait exceed 60 minutes? (logistic regression, random forest, neural network/MLP).
5. **Clustering:** k-means on each day's 24-hour wait profile to find types of days.

## Key results

| Finding | Number |
|---|---|
| Average general-lane vehicle wait | 93 min (SENTRI 15 min, Ready 72 min) |
| SENTRI time saved for a daily commuter | about 78 min per crossing, about 326 hours a year |
| Worst hour of the week | Saturday 4–5 pm, 155 min on average |
| World Cup effect | +29 min vs. other days |
| Rain effect | −20 min (fewer people cross) |
| Random forest, predicting minutes | MAE 27.9 min, R² 0.47 (baseline MAE 31.6, R² 0.37) |
| Random forest, "over 60 minutes?" | 79% accuracy, 84% precision, 83% recall (always "yes": 63%) |

## How to run

1. Install [Anaconda](https://www.anaconda.com/download) and open `San_Ysidro_Wait_Times.ipynb` in Jupyter Notebook.
2. Click **Run → Run All Cells**.
3. The notebook uses the cached data in `border_project/` (`raw_waits.csv`, `weather_hourly.csv`). Delete those two files to download fresh data from CBP and Open-Meteo (a few minutes, needs internet).

Libraries: pandas, numpy, matplotlib, scikit-learn, requests, holidays.

## Repository contents

- `San_Ysidro_Wait_Times.ipynb` – commented code with all printed outputs
- `border_project/raw_waits.csv` – raw hourly CBP data
- `border_project/weather_hourly.csv` – raw hourly weather
- `border_project/model_data.csv` – cleaned, merged dataset used for modeling
- `border_project/*.csv` – result tables (regression, classification, clusters, effects, best time to cross)
- `border_project/*.png` – charts used in the presentation
- `DATA_DICTIONARY.md` – column definitions

## Limitations

CBP wait times are estimates reported by officers and are often rounded. Historical data does not include the number of lanes open, which drives much of the hour-to-hour variation. The data covers 14 months, so it includes one summer and one World Cup.
