# Recipe: BigQuery → ML Pipeline

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Tags:** `bigquery`, `bqml`, `pipeline`, `cloud`
> **Colab Advantage:** 🔗 Native BigQuery auth + GPU for model training

## 🎯 Goal
Build an end-to-end ML pipeline from **BigQuery** — query data at warehouse scale, feature engineer, train models, and deploy predictions back.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a BigQuery ML pipeline.
**Dataset:** [BQ_TABLE or "bigquery-public-data.samples.natality"]
1. Auth: Connect to BigQuery via google.auth
2. Query: Run SQL to extract training data (show cost estimate)
3. EDA: Profile query results (describe, distributions, correlations)
4. Feature Engineering: Create features from BQ columns
5. Train: Model on GPU (sklearn/PyTorch) with BQ data
6. Evaluate: Metrics, feature importance, learning curves
7. Predict: Score new data, write predictions back to BQ table
8. BQML Alternative: Show equivalent using BigQuery ML (SQL-only)
```

## 💻 Key Output
```python
from google.cloud import bigquery
client = bigquery.Client()
df = client.query("SELECT * FROM `project.dataset.table` LIMIT 100000").to_dataframe()
# Queried 100K rows (processed 2.3 GB, estimated cost: $0.01)
# Trained XGBoost: AUC=0.89, F1=0.84
# Predictions written to `project.dataset.predictions`
```

## 🔗 Related: [BigQuery Public Datasets](bigquery-public-datasets.md) · [BigQuery Dashboard](bigquery-dashboard.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
