# Household Electricity Load Forecasting

Compare seven models on hourly household active power. The project includes exploratory analysis and a fast comparison against the previous hour's power.

```sh
python -m pip install -r requirements.txt
python LoadForecasting.py --synthetic --quick
```

For real data, download and extract the original text file, then run `python LoadForecasting.py --data household_power_consumption.txt`. Use `--quick` to run the previous-hour baseline and linear regression. `python EDAplusVisuals.py` downloads the dataset directly and displays the exploratory plots. [UCI Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

## Evaluation

Minute-level measurements are aggregated to hours. Missing values are carried forward, and scaling is fit on the chronological training split. MAE and RMSE are reported in the original active-power units.

Linear Regression, XGBoost, CatBoost, LSTM, GRU, and ConvLSTM use observed history for one-step predictions. ARIMA reports a separate multi-hour forecast across the test period. Compare it only with models evaluated under the same forecast conditions. The synthetic mode is for checking the code and CLI.

## Example result

In the synthetic quick check, linear regression reached **0.030 MAE** versus **0.087** for the previous-hour baseline. Run on the UCI series to evaluate performance with measured loads.
