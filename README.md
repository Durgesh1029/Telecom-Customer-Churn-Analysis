
# Telecom-Customer-Churn-Analysis

## Project Overview

This project involves an in-depth data analysis of a telecommunications customer dataset (`Tel_churn.csv`) to identify and visualize the key factors contributing to customer churn. The analysis uses Q-Q plots, box plots, bar plots, and correlation heatmaps to derive actionable observations for reducing customer attrition.

**Date of Analysis:** June 2, 2025

## Data Preprocessing Steps

The following cleaning and transformation steps were applied to the raw data:

*   **Total Charges:** Converted to a numeric type, with non-numeric values coerced to NaN. Missing `TotalCharges` (NaNs) were filled with 0.
*   **Senior Citizen:** Converted from binary (0, 1) to categorical ('No', 'Yes').
*   **Churn:** Converted from categorical ('Yes', 'No') to binary (1, 0) for easier analysis.

## Key Findings and Observations

The data analysis yielded the following critical insights:

### 1. Monthly Charges and Churn

Customers who churn have significantly higher monthly charges compared to those who do not churn.

*   **Churners (1):** Mean Monthly Charges = 74.441332, Median = 79.650.
*   **Non-Churners (0):** Mean Monthly Charges = 61.265124, Median = 64.425.
*   The interquartile range for churned customers is slightly shifted upwards, suggesting that higher costs may contribute to churn.

### 2. Customer Tenure

Shorter customer tenure (time with the company) is strongly associated with churn.

*   **Churners (1):** Mean Tenure = 17.979133 months, Median = 10.0 months.
*   **Non-Churners (0):** Mean Tenure = 37.569965 months, Median = 38.0 months.
*   Newer customers are significantly more likely to churn.

### 3. Internet Service and Churn Rate

The type of internet service is a major factor in churn, with **Fiber optic** service exhibiting the highest churn rate.

*   Customers with **Fiber optic** service have the highest churn rate (40%).
*   Customers with **DSL** service have the second-highest churn rate (around 20%).
*   Customers with **No** internet service have the lowest churn rate.

### 4. Correlation Analysis

*   There is a **negative correlation** between **Tenure** and **Churn** (-0.35).
*   This indicates that customers with a longer tenure are less likely to churn.
*   **Total Charges** and **Tenure** have a positive and high correlation (0.83).

### 5. Senior Citizens (Q-Q Plot Analysis)

*   The Monthly Charges for both senior and non-senior citizens do not follow a normal distribution, especially at the extremes.
*   For senior citizens, the upper tail is a bit heavier, meaning they tend to have some higher monthly charges compared to non-seniors, which potentially increases churn risk.

## Technical Stack

This project was developed using standard Python libraries for data science:

*   `pandas` (pd)
*   `numpy` (np)
*   `matplotlib.pyplot` (plt)
*   `seaborn` (sns)
*   `scipy.stats` (stats)
*   `os`

```
