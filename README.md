# Predictive Analytics Using Historical Data — Project 3

## Project objective
Build a regression-based forecasting workflow that cleans historical data, engineers time-based predictors, evaluates models on a chronological holdout set, visualizes performance, and forecasts future monthly sales.

## Contents
- `Predictive_Analytics_Project_3.ipynb` — complete Google Colab/Jupyter notebook
- `data/historical_sales.csv` — reproducible synthetic monthly sales dataset (2015–2024), including a few missing values for preprocessing practice
- `outputs/PROJECT_REPORT_TEMPLATE.md` — report template for documenting findings
- `requirements.txt` — Python dependencies

## Run in Google Colab (recommended)
1. Download and extract this ZIP on your computer.
2. Open https://colab.research.google.com/
3. Choose **File → Upload notebook** and upload `Predictive_Analytics_Project_3.ipynb`.
4. In the notebook, run cells from top to bottom.
5. When asked to upload data, select `data/historical_sales.csv` from the extracted project folder.
6. Review the evaluation metrics, charts, and forecast. The final notebook cell downloads the output CSV files.

The notebook also has a built-in synthetic-data fallback, so it can run even if you skip uploading the CSV.

## Use your own dataset
Your CSV should contain:
- `date`: a date column with monthly observations
- `sales`: a numeric target column to forecast

Use authorized data and ensure it has at least 24 monthly observations. If your target is not called `sales`, rename the column or adapt the notebook accordingly. The notebook sorts dates, aggregates duplicate dates, creates a complete monthly timeline, handles invalid/negative target values, and interpolates missing values.

## Methods
- Cleaning: date parsing, numeric conversion, duplicate aggregation, monthly frequency alignment, missing-value interpolation
- Features: calendar fields, lagged values (1, 2, 3, 6, 12 months), rolling means
- Models: Ridge Regression and Random Forest Regression
- Validation: chronological 80/20 holdout
- Metrics: MAE, RMSE, R²
- Forecasting: recursive multi-step forecast using the model with the lowest holdout RMSE

## Dataset transparency
The included dataset is **synthetic demonstration data**, not real sales records from a company or organization. It is intended for learning and testing the workflow. Clearly state this in any submission report. Replace it with a real, permitted dataset if your assignment requires real historical observations.

## Dependencies
Install locally, if needed:
`pip install -r requirements.txt`

For Google Colab, the common packages are already available; if necessary run:
`!pip install -r requirements.txt`
