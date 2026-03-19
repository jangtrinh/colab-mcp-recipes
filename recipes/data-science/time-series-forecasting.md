# Recipe: Time Series Forecasting (Prophet)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `timeseries`, `prophet`, `forecast`, `statsmodels`
> **Colab Advantage:** 📦 Pre-installed ecosystem — pandas, matplotlib, sklearn ready to go

## 🎯 Goal
**Forecast** future values from time series data — sales, traffic, weather, stock prices — with confidence intervals and seasonality decomposition.

## 📝 Prompt Template
```
Using Colab MCP, create a time series forecasting notebook.
**Data:** [CSV_URL or "generate sample sales data"]
**Forecast Horizon:** [30 days | 12 months | custom]
1. Setup: Install prophet. Load and validate time series data.
2. EDA: Plot trend, seasonality (weekly, monthly, yearly), outliers
3. Models: Compare 3 approaches
   - Facebook Prophet (automatic seasonality)
   - ARIMA/SARIMA (statsmodels)
   - Simple baselines (moving average, exponential smoothing)
4. Evaluate: Train/test split, MAE, MAPE, RMSE
5. Forecast: Generate predictions with 95% confidence intervals
6. Changepoint Detection: Identify trend shifts
7. What-if: Holiday effects, promotional impact scenarios
8. Export: Forecast CSV + interactive Plotly chart
```

## 💻 Key Output
```python
from prophet import Prophet
model = Prophet(yearly_seasonality=True, weekly_seasonality=True)
model.fit(df)
future = model.make_future_dataframe(periods=90)
forecast = model.predict(future)
# MAPE: 4.2% | Next 90 days forecast with 95% CI
# Detected 3 changepoints: 2024-03, 2024-08, 2025-01
```

## 🔗 Related: [Anomaly Detection](anomaly-detection.md) · [A/B Test Analysis](ab-test-analysis.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
