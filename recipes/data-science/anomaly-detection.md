# Recipe: Anomaly Detection in Data

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `anomaly`, `isolation-forest`, `outlier`, `monitoring`
> **Colab Advantage:** 📦 Pre-installed sklearn makes anomaly detection instant

## 🎯 Goal
Detect **anomalies and outliers** in datasets — for fraud detection, system monitoring, quality control, and unusual pattern discovery.

## 📝 Prompt Template
```
Using Colab MCP, create an anomaly detection notebook.
**Data:** [CSV_URL or "generate synthetic data with injected anomalies"]
1. Statistical Methods: Z-score, IQR, Mahalanobis distance
2. ML Methods: Isolation Forest, Local Outlier Factor, One-Class SVM
3. Deep Learning: Autoencoder-based (if GPU available)
4. Visualization: Scatter plots with anomalies highlighted, time series with anomaly bands
5. Comparison: Precision, recall, F1 across methods
6. Threshold Tuning: ROC curve for contamination parameter
7. Export: Flagged records CSV + anomaly report
```

## 💻 Key Output
```python
from sklearn.ensemble import IsolationForest
clf = IsolationForest(contamination=0.05, random_state=42)
predictions = clf.fit_predict(X)
# Found 127 anomalies in 2,540 records (5.0%)
# Precision: 0.89 | Recall: 0.92 | F1: 0.90
```

## 🔗 Related: [Time Series Forecasting](time-series-forecasting.md) · [Data Quality Check](../automation/data-quality-check.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
