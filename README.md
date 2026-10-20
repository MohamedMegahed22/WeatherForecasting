# Weather Forecasting with Machine Learning

**Predicting tomorrow's maximum temperature in Erzurum, Türkiye, using historical weather data and Ridge Regression.**

A graduation project demonstrating an end-to-end data science workflow: data acquisition, preprocessing, feature engineering, chronological backtesting, and evaluation.

> **Repository status:** This repository currently contains project documentation. The implementation, dataset, and executable setup instructions have not yet been added. Results below are reported in the graduation project report and have not been independently reproduced from this repository.

## At a glance

| Item | Details |
| --- | --- |
| Task | Next-day maximum temperature prediction |
| Location | Erzurum, Türkiye |
| Historical period | January 1, 1970 - December 31, 2024 |
| Dataset size | More than 20,000 daily records |
| Data source | Open-Meteo Historical Weather API |
| Approach | Supervised learning / regression |
| Model | Ridge Regression |
| Language | Python |
| Evaluation | Chronological backtesting; mean absolute error (MAE) |

## Contents

- [Project overview](#project-overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Reported results](#reported-results)
- [Repository contents and usage](#repository-contents-and-usage)
- [Limitations and future work](#limitations-and-future-work)
- [Report and references](#report-and-references)

## Project overview

The goal is to estimate the following day's maximum temperature from daily historical weather observations. The project explores how recent weather trends and seasonal patterns can improve a regularized linear regression model.

Ridge Regression was selected to address correlated input features through coefficient regularization. The project focuses on a single numerical forecast rather than a complete weather forecast.

## Dataset

The report describes daily weather data obtained through the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api).

| Feature group | Variables described in the report |
| --- | --- |
| Temperature | Maximum, minimum, and mean temperature |
| Precipitation | Total precipitation, rain, and snowfall |
| Wind | Maximum wind speed |
| Calendar | Year, month, day, and day of year |
| Engineered features | Rolling averages and seasonal expanding means |

The dataset spans 1970-2024 for Erzurum, Türkiye. The raw data and API request configuration are not included in this repository yet.

## Methodology

### 1. Clean and prepare the data

- Remove columns with more than 5% missing values.
- Forward-fill remaining missing values, including missing snowfall observations.
- Standardize column names to lowercase.
- Convert the date index to a datetime representation.

### 2. Define the prediction target

The target is the next day's maximum temperature: each day's input features are paired with the following day's `temp_max` value.

### 3. Engineer temporal features

- **Recent trends:** Compute 3-day and 14-day rolling averages for maximum, minimum, and mean temperature, plus precipitation.
- **Seasonal patterns:** Compute expanding means grouped by month and day of year.

These features capture both short-term weather patterns and longer-term seasonal behavior.

### 4. Train and backtest

Fit a Ridge Regression model and evaluate it using a custom chronological backtesting procedure. Training uses past observations to predict later observations, preserving time order.

The report does not specify the regularization parameter, complete predictor list, or exact backtesting window configuration. Those details should accompany the implementation for reproducibility.

## Reported results

| Model configuration | Mean absolute error (MAE) |
| --- | ---: |
| Baseline using primary weather variables | Approximately 5.14 °F |
| With rolling averages and seasonal means | Approximately 4.79 °F |

Feature engineering reduced the reported MAE by approximately **0.35 °F**, or **6.8%** relative to the baseline. Lower MAE indicates better average predictive accuracy. The percentage is calculated from the rounded values in the report.

> The report labels these errors in degrees Fahrenheit. Because the data acquisition code is not present, the temperature-unit configuration has not been verified. These figures describe the reported experiment, not a guarantee of future performance.

## Repository contents and usage

```text
WeatherForecasting/
└── README.md    # Project overview, methodology, and reported findings
```

Start with the methodology and results above to understand the project. There is currently no runnable training script, notebook, dependency file, or dataset in this repository, so installation and execution commands are not yet available.

To make the experiment reproducible, future additions should include:

- The data acquisition script and API parameters, including units.
- Preprocessing, feature engineering, training, and backtesting code.
- Dependency versions and instructions for running the workflow.
- Evaluation outputs and the exact validation configuration.

## Limitations and future work

The report notes larger prediction errors during anomalous weather events, when temperatures depart substantially from typical historical patterns. Forward-filling missing observations is also an assumption that should be assessed for each weather variable.

Potential extensions include:

- Adding atmospheric predictors such as barometric pressure.
- Comparing Ridge Regression with Random Forest and XGBoost.
- Exploring deep learning methods for time-series forecasting.
- Examining seasonal errors and performance during extreme events.
- Publishing the full workflow and checking that every feature uses only information available at prediction time.

## Report and references

This README is based on **Graduation Project Report: Weather Prediction using Machine Learning**, supplied with the project. The report PDF is not currently stored in this repository.

- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) - the data source identified in the report.

The reported findings and methodology are summarized here; full implementation details and the report's complete bibliography remain in the original report.
