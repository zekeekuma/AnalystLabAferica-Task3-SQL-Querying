# Codveda Technologies - Business Analytics Internship

Ezekiel Ekuma

## Overview

This repository contains three completed tasks for the Codveda Technologies
Business Analytics Internship, spanning exploratory data analysis, business
intelligence dashboarding, and predictive machine learning.

## Task 1: Exploratory Data Analysis (Level 1)

**Dataset:** Iris flower dataset

**What was done:**

- Statistical summaries (mean, median, mode, standard deviation) across
  sepal/petal length and width
- Distribution analysis and species-level comparisons
- Data visualizations (histograms, scatter plots) to identify patterns
  separating the three iris species

## Task 2: Business Intelligence and Reporting (Level 2)

**Tool:** Power BI

**Dataset:** Telecom customer churn data

**What was done:**

- Built an interactive dashboard for churn monitoring
- Implemented filters and drill-downs for customer segments
- Surfaced key churn drivers for business decision-making

## Task 3: Predictive Analytics & Machine Learning (Level 3, Bonus)

**Datasets:** Boston Housing (regression), Telecom Customer Churn (classification)

**Part A - House Price Regression:**

- Model: Linear Regression
- Performance: MAE = 3.19, RMSE = 4.93, R2 = 0.669
- Key finding: largest prediction errors clustered around houses priced at
  exactly $50,000, traced to a top-coding artifact in the original dataset
  (any home worth $50k+ was recorded as exactly 50.0) rather than a model
  weakness. Flagged as a data limitation affecting reliability of
  predictions near or above that threshold.

**Part B - Customer Churn Classification:**

- Model: Logistic Regression, tested both default and class-weighted versions
- Baseline model: 86% accuracy, but only caught 25% of actual churners
  (misleading due to class imbalance - only ~14% of customers churn)
- Balanced model (`class_weight="balanced"`): 78% accuracy, catches 76% of
  actual churners
- Recommendation: the balanced model is the better business choice, since
  missing a real churner costs the company an entire customer relationship,
  while a false alarm only costs one unnecessary retention offer

## Tools Used

Python (Pandas, Matplotlib, scikit-learn), Power BI, Jupyter Notebook via VS Code

## Author

Ezekiel (Jakes) Ekuma
[LinkedIn](https://linkedin.com/in/your-profile) - [GitHub](https://github.com/zekeekuma)# AnalystLabAferica-Task3-SQL-Querying
