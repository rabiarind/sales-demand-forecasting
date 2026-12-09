# Sales Demand Forecasting Using Machine Learning

## Project Overview

This project focuses on forecasting daily sales demand using historical retail transaction data and machine learning techniques. The objective is to identify demand patterns, analyze weekly and monthly sales trends, and predict future daily demand.

The project uses Python, Pandas, Scikit-learn, and XGBoost to build and evaluate predictive models.

## Dataset

**Source:** UCI Machine Learning Repository – Online Retail Dataset

- Original records: 541,909 transactions
- Original features: 8
- Dataset period: December 2010 – December 2011
- Cleaned transaction records: 524,878
- Daily observations after date aggregation: 374

The target variable is `Daily_Demand`, representing the total quantity of products sold per day.

## Data Preprocessing

The following preprocessing operations were performed:

- Removed duplicate transactions.
- Excluded cancelled invoices.
- Removed transactions with zero or negative quantities.
- Removed transactions with zero or negative unit prices.
- Handled missing product descriptions.
- Converted transaction dates into daily records.
- Filled dates without recorded transactions with zero demand.

Missing CustomerID values were retained because customer identification was not required for daily demand aggregation.

## Exploratory Data Analysis

The analysis included:

- Daily sales demand trends.
- Average demand by weekday.
- Monthly total demand.
- Identification of high- and low-demand periods.

### Key Findings

- Thursday recorded the highest average weekday demand.
- Saturday recorded zero demand in the aggregated dataset.
- November recorded the highest monthly demand.
- February recorded the lowest monthly demand.

## Feature Engineering

The following features were created:

| Feature | Description |
|---|---|
| Day | Day of the month |
| Month | Month number |
| DayOfWeek | Weekday number |
| IsWeekend | Weekend indicator |
| Lag_1 | Previous day's demand |
| Lag_7 | Demand from seven days earlier |
| Lag_14 | Demand from fourteen days earlier |
| Lag_28 | Demand from twenty-eight days earlier |
| Rolling_Mean_7 | Previous seven-day average |
| Rolling_Mean_14 | Previous fourteen-day average |

## Machine Learning Models

Three approaches were evaluated:

1. Baseline Forecasting
2. Random Forest Regressor
3. XGBoost Regressor

A chronological train-test split was used to preserve the time order of observations.

- Training observations: 316
- Testing observations: 30

## Model Performance

| Model | MAE | RMSE |
|---|---:|---:|
| Baseline | 13,907.07 | 18,628.13 |
| Random Forest | 6,970.63 | 13,494.42 |
| XGBoost | **6,550.00** | **13,308.27** |

### Final Model Results

The XGBoost model achieved:

- **MAE:** 6,550.00
- **RMSE:** 13,308.27
- **R² Score:** 0.4399
- **MAE Improvement over Baseline:** 52.9%

XGBoost achieved the lowest MAE and RMSE among the evaluated models.

## Feature Importance

The five most important features identified by XGBoost were:

1. Lag_7
2. DayOfWeek
3. IsWeekend
4. Month
5. Lag_28

These results indicate that recent weekly demand patterns and weekday information contributed substantially to the model's predictions.

## Technologies Used
