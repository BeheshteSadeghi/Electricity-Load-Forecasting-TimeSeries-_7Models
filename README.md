# Household Electricity Load Forecasting

Benchmarks time-series models on hourly household active power and includes exploratory charts.

[Run the project](#quick-start) · [Verification](#verification) · [Files](#repository-map)

| | |
| --- | --- |
| Stack | Python · TensorFlow · scikit-learn · statsmodels |
| Entry point | [`LoadForecasting.py`](LoadForecasting.py) |
| Focus | load-forecasting · time-series · keras · energy-consumption |

## How it works

`Minute readings → hourly series → chronological training → one-step and multi-step evaluation`

## Quick start

```sh
python -m pip install -r requirements.txt
python LoadForecasting.py --synthetic --quick
```

For real data, download and extract the original text file, then run `python LoadForecasting.py --data household_power_consumption.txt`. Use `--quick` to run the previous-hour baseline and linear regression. `python EDAplusVisuals.py` downloads the dataset directly and displays the exploratory plots. [UCI Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

## Evaluation

Minute-level measurements are aggregated to hours. Missing values are carried forward, and scaling is fit on the chronological training split. MAE and RMSE are reported in the original active-power units.

Linear Regression, XGBoost, CatBoost, LSTM, GRU, and ConvLSTM use observed history for one-step predictions. ARIMA reports a separate multi-hour forecast across the test period. Compare it only with models evaluated under the same forecast conditions. The synthetic mode is for checking the code and CLI.

## Verification

The synthetic quick check returned 0.030 MAE for linear regression and 0.087 for the previous-hour baseline.

## Repository map

| Path | Purpose |
| --- | --- |
| [`LoadForecasting.py`](LoadForecasting.py) | Model and baseline runner |
| [`EDAplusVisuals.py`](EDAplusVisuals.py) | Exploratory charts |
| [`requirements.txt`](requirements.txt) | Dependencies |

## Scope

Full real-data runs require the UCI download. ARIMA uses a different horizon from the one-step models.
