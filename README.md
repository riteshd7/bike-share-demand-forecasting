# Bike-Share Demand Forecasting

Predict hourly bike rentals for the next day and compare the forecasts
with a simple baseline that uses demand from the same hour last week.

## Forecasting problem

Each evening, predict the number of bike rentals in each hour of the
following day. Use only information available when the forecast is issued.

For the baseline, use the rental count from the same hour one week earlier.

## Data

We use `hour.csv` from the [UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike%2Bsharing%2Bdataset).
Download the dataset and extract `hour.csv` to `data/raw/hour.csv`.

The `dteday` and `hr` columns identify each observation's date and hour.
The target, `cnt`, is the total number of rentals for that hour.
