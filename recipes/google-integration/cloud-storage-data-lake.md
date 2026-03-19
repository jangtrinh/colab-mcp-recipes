# Recipe: Cloud Storage Data Lake

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `gcs`, `data-lake`, `parquet`, `duckdb`
> **Colab Advantage:** 🔗 Native GCS auth + pandas/duckdb for querying cloud storage

## 🎯 Goal
Work with **Google Cloud Storage** as a data lake — read/write Parquet, query with DuckDB, and manage datasets at scale.

## 📝 Prompt Template
```
Using Colab MCP, create a GCS data lake notebook.
1. Auth: Connect to GCS bucket
2. List: Browse bucket contents, show sizes and types
3. Read: Load Parquet/CSV files directly from GCS into pandas
4. Query: Use DuckDB to SQL-query Parquet files in-place (no download!)
5. Write: Save processed results back to GCS as Parquet
6. Partition: Organize data by date/category for efficient queries
7. Cost: Compare GCS storage vs BigQuery costs
```

## 💻 Key Output
```python
import duckdb
conn = duckdb.connect()
df = conn.execute("SELECT * FROM 'gs://bucket/data/*.parquet' WHERE date > '2024-01-01'").df()
# Queried 2.3 GB of Parquet in 1.8s (no BigQuery costs!)
```

## 🔗 Related: [BigQuery ML Pipeline](bigquery-ml-pipeline.md) · [CSV → Insights](../data-analysis/csv-to-insights.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
