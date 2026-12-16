# Inventory Supply Chain - Dashboard

This repository contains Jupyter notebooks
for the Inventory and Supply Chain project.

## Notebooks

- Demand Forecasting
- Data Analysis
- Inventory Prediction

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Machine Learning

## Author

Damodharan S M
## WORK FLOW
DATA CHART

Data covers 2013 to 2017, with 10 stores and 50 items
Strong upward trend year over year
Clear yearly seasonality with a mid-year peak and a January low
Visible weekly cycle

## MONTH/WEELKY ANALYZER CHART
Dataset: 2013 to 2017, 10 stores, 50 items
Strong upward trend year over year
Yearly seasonality with a July peak and a January low

## Actual vs Pretector total sales chart
<img width="967" height="377" alt="image" src="https://github.com/user-attachments/assets/da7f547a-85c1-483d-80c0-8179d95c15dd" />

Weekly cycle with Sunday highest and Monday lowest
Large differences between stores, so the model needs store-level forecasts

## Model Forcasting Fig
  <img width="765" height="461" alt="image" src="https://github.com/user-attachments/assets/2cdc17a3-22ff-4ec6-9231-4e96b4eb13c8" />

  ## model trainng result
  Built a LightGBM demand forecasting model for 500 store-item series (913K records), reducing forecast error by ~30% versus a seasonal baseline (SMAPE 12.46%).
  LightGBM achieved a SMAPE of 12.46% and MAE of 5.92 on the Oct to Dec 2017 validation set, a ~30% improvement over a seasonal-naive baseline (17.86% SMAPE)

