# Weather Forecasting with Machine Learning

**Predicting tomorrow's maximum temperature in Erzurum, Türkiye, using historical weather data.**

A graduation project exploring data preparation, temporal feature engineering, and chronological backtesting in Python. The main branch includes the project notebook and dataset originally stored on master.

## Start here

- [Project notebook](predictLive.ipynb) - preprocessing, Ridge Regression, feature engineering, gradient boosting, and saved evaluation outputs.
- [Weather dataset](weather.csv) - daily historical weather observations.

## Contents

- [Project overview](#project-overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Run the notebook](#run-the-notebook)
- [Limitations and future work](#limitations-and-future-work)
- [Report and references](#report-and-references)

## Project overview

| Item | Details |
| --- | --- |
| Task | Next-day maximum temperature regression |
| Location | Erzurum, Türkiye, as described in the report |
| Data source | Open-Meteo Historical Weather API, according to the report |
| Reported period | January 1, 1970 - December 31, 2024 |
| Implementation | Python / Jupyter Notebook |
| Models in the notebook | Ridge Regression and HistGradientBoostingRegressor |
| Evaluation | Expanding training windows; mean absolute error (MAE) |

The goal is to estimate the following day's maximum temperature from daily weather observations, combining recent weather trends with seasonal patterns.

## Dataset

The included `weather.csv` contains temperature, precipitation, rain, snowfall, maximum wind speed, and calendar fields. The report attributes the data to the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api).

The CSV contains 20,090 records after the header, including a final empty record. Its dated observations begin on December 31, 1969 and end on December 30, 2024; these boundaries differ from the report. The file also contains empty extra columns. The acquisition script and explicit unit configuration are not included.

## Methodology

### 1. Prepare the data

The notebook loads `weather.csv`, keeps columns with a missing-value fraction below `0.5`, forward-fills missing observations, and converts the date index to datetime. **The code uses a 50% threshold; the report describes 5%.**

### 2. Define the target

The target is the next day's `temp_max`, created with a one-row negative shift.

### 3. Train and backtest

The baseline is `Ridge(alpha=0.1)`. The backtesting function starts with 3,650 rows and advances in 90-row steps, training on preceding observations. Predictors exclude `target`, `year`, `month`, `day`, and `day_of_year`.

### 4. Engineer features

The notebook adds 3-day and 14-day rolling averages and relative differences for `temp_max`, `temp_min`, and `precipitation`. It also adds expanding means grouped by month and day of year. The later experiment uses `HistGradientBoostingRegressor`.

## Results

The report and saved notebook outputs describe different results and should be read separately.

| Source | Configuration | MAE |
| --- | --- | ---: |
| Graduation report | Baseline | Approximately 5.14 °F |
| Graduation report | With engineered features | Approximately 4.79 °F |
| Saved notebook output | Ridge baseline | 1.6573 |
| Saved notebook output | Later gradient boosting experiment | 1.5750 |

The report's rounded figures imply an approximately 6.8% reduction in MAE. Notebook values are preserved saved outputs, not results reproduced during repository organization; their temperature unit is not explicitly documented in the supplied files.

## Run the notebook

```text
WeatherForecasting/
├── README.md
├── predictLive.ipynb
└── weather.csv
```

Use Python with Jupyter, pandas, scikit-learn, and matplotlib. The notebook metadata records Python 3.11.9; package versions are not pinned.

```bash
git clone https://github.com/MohamedMegahed22/WeatherForecasting.git
cd WeatherForecasting
python -m pip install jupyter pandas scikit-learn matplotlib
python -m notebook predictLive.ipynb
```

Keep the notebook and `weather.csv` in the same directory. Open the notebook and run cells in order. Access to this private repository requires GitHub authentication. These setup commands have not been execution-tested, and the original notebook may need the data-quality fixes noted below.

## Limitations and future work

The project files were preserved during the move to `main`. Before treating the notebook as a reproducible benchmark, review these issues:

- Remove the empty CSV record and validate date coverage and temperature units.
- Drop rows without a known next-day target rather than forward-filling the target.
- Handle zero denominators in rolling relative differences.
- Correct the diagnostic `diff` expression: it currently computes `predicted - abs(actual)`, which is neither signed error nor absolute error. The MAE calls themselves use scikit-learn's `mean_absolute_error`.
- Reconcile the report with the notebook's threshold, feature set, models, and results.
- Pin dependency versions and rerun from a clean kernel.

Future research described in the report includes additional atmospheric predictors such as barometric pressure, Random Forest and XGBoost comparisons, deep learning methods, and closer analysis of anomalous weather events.

## Report and references

This project overview draws on **Graduation Project Report: Weather Prediction using Machine Learning** and the included notebook. The report PDF is not stored in this repository.

- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

The original project history remains on `master`; the project files are also available on the default `main` branch with this documentation.
