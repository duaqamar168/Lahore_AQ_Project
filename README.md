# Lahore PM2.5 Forecasting (24 hours ahead)

Machine Learning course project - Dua Qamar (SAP ID 70146773), Sohaib Mehdi ( SAP ID 70146315) Section I

## Problem
Predict the PM2.5 level in Lahore 24 hours ahead from current pollutant and weather data.
Type: regression.

Project questions:
1. Can weather and pollutant data predict tomorrow's PM2.5 in Lahore?
2. Which model performs best compared with the baseline "same as today"?
3. Which features matter most?

## Dataset
- Source: Open-Meteo Air Quality API and Historical Weather API (hourly data for Lahore)
- Period: Aug 2022 - Oct 2026
- Size: 37,296 rows x 16 columns (37,195 rows after cleaning)
- Target: PM2.5 24 hours later; 17 input features
- Note: air quality values are modeled (CAMS), not ground sensors
- Details: see Dataset/Dataset_Information.txt

## How to run
1. Open Code/ML_Project.ipynb in Google Colab.
2. Run all cells (the first cell downloads the data from the Open-Meteo APIs).
   If the API is not available, load Dataset/lahore_air_quality.csv instead
   and change the file path in the data loading cell.
3. Install the libraries: pip install -r Code/requirements.txt (Python 3.13)

## Method
- Cleaning: removed 77 rows at the start with no pollutant data, set 37 negative ozone values to 0, no duplicates.
- Features: 15 pollutant and weather columns plus hour and month.
- Split: time-based 70/30 with a 24-hour gap to avoid leakage; scaling fitted on training data only.
- Baselines: training mean, and "same as today".
- Models: Linear Regression, Ridge, Decision Tree, Random Forest, KNN, XGBoost.
- Tuning: RandomizedSearchCV with TimeSeriesSplit on the training data only.
- Metrics: MAE, RMSE, R2, MAPE. Feature importance: permutation importance.

## Main results (test set, Jul 2025 - Oct 2026)
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Baseline: mean | 35.03 | 47.54 | 0.00 |
| Baseline: same as today | 19.84 | 28.81 | 0.63 |
| Linear Regression | 18.44 | 26.23 | 0.70 |
| Tuned Random Forest | 18.14 | 26.34 | 0.69 |
| Tuned XGBoost | 18.09 | 26.03 | 0.70 |

## Folders
- Code/ - notebook and requirements.txt
- Dataset/ - dataset information (and the CSV file)
- Report/ - project report (PDF)
- Presentation/ - presentation (PPTX)
- Links.txt - dataset source and other links
