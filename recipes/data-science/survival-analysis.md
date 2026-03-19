# Recipe: Survival Analysis (Kaplan-Meier)

> **Difficulty:** 🔴 Advanced · **Time:** ~15 min · **Tags:** `survival`, `lifelines`, `churn`, `medical`
> **Colab Advantage:** 📦 Pre-installed numpy/scipy foundation for lifelines

## 🎯 Goal
Analyze **time-to-event data** — customer churn prediction, clinical trial analysis, equipment failure forecasting with Kaplan-Meier curves and Cox regression.

## 📝 Prompt Template
```
Using Colab MCP, create a survival analysis notebook.
**Data:** [CSV_URL or "generate subscription churn data"]
1. Setup: Install lifelines. Load and prepare survival data (duration + event columns)
2. Kaplan-Meier: Estimate survival curves with confidence intervals
3. Log-Rank Test: Compare survival between groups (plan type, cohort)
4. Cox Regression: Identify risk factors (hazard ratios + p-values)
5. Predictions: Predict median survival time for new customers
6. Visualization: Survival curves, hazard function, forest plot
7. Business Application: Churn risk scoring per customer
```

## 💻 Key Output
```python
from lifelines import KaplanMeierFitter, CoxPHFitter
kmf = KaplanMeierFitter()
kmf.fit(df['duration'], df['churned'])
# Median survival time: 14.2 months
# 6-month survival rate: 72.3%
# Cox: pricing_plan (HR=0.65, p<0.001) — premium retains better
```

## 🔗 Related: [Customer Segmentation](customer-segmentation.md) · [Time Series Forecasting](time-series-forecasting.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
