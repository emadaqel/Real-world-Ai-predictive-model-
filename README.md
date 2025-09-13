Sales Forecasting Model for Retail Departments
This project provides a sales forecasting model for retail departments, utilizing historical transaction data. The model integrates Gregorian and Hijri calendar features, alongside special event indicators (e.g., Ramadan, Eid), to enhance prediction accuracy. The primary objective is to deliver department-specific sales forecasts, aiding in inventory management, staffing, and strategic planning.

Features
The model incorporates a diverse set of features to capture various influences on sales:
•
Date & Time: Gregorian (weekday, month, year, quarter, day of year, week of year, days from/to month end) and Hijri calendar (year, month, day) features.

•
Event Indicators: Flags for weekends, workdays, and major Islamic holidays (Ramadan, Eid al-Fitr, Eid al-Adha), including interaction terms.

•
Payday Indicators: Features identifying Gregorian and Hijri payday periods (e.g., month-end, mid-month) to account for spending patterns.

•
Lagged Sales: Previous day's, week's, and two-week's sales data (sales_lag_1, sales_lag_7, sales_lag_14) for each department.

•
Other Effects: Pre- and post-weekend effects, and encoded categorical features for department and month names.

Methodology

Data Processing

1.
Data Loading & Cleaning: Loads transaction data, converts transaction_day to datetime, and total_net_sales_per_department_per_day to float. Handles missing values and duplicates.

2.
Feature Engineering: Generates a rich set of features including Gregorian and Hijri calendar components, holiday indicators (Ramadan, Eid), payday flags, and lagged sales data. Categorical features like department_name and month_name are label encoded.

3.
Data Filtering: Excludes specific departments with potentially insufficient or irregular data to improve model robustness.

Model Training & Evaluation

1.
Data Split: Divides the dataset into training (before '2025-05-31') and testing (from '2025-05-31' onwards) sets.

2.
Feature Selection: Uses a predefined subset of relevant features for model input.

3.
Department-wise Training: Trains a separate XGBRegressor model for each department, allowing for tailored predictions. Models are configured with n_estimators=250, random_state=42, learning_rate=0.015, and max_depth=3.

4.
Performance Metrics: Evaluates each model using Root Mean Squared Error (RMSE) and R-squared (R²) on both training and testing sets.

5.
Feature Importance: Provides insights into the most influential features for each department's model.

Sales Prediction

1.
Future Forecasting: Generates predictions for future dates (e.g., the next 10 days) by applying the same feature engineering steps and using the trained department-specific models.

2.
Results: Aggregates and displays daily predicted sales for each department, along with total predicted sales for the forecast period.

Getting Started

To run this sales forecasting model, follow these steps:

Prerequisites

Ensure Python 3.x is installed.

Installation

1.
Clone the repository:

2.
Install dependencies:

Data

The model requires a CSV file named last 5 years of transaction by department plus quantity.csv in the project root. It should contain transaction_day (DD/MM/YYYY), total_net_sales_per_department_per_day, and department_name.

