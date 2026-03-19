# Recipe: BigQuery Public Dataset Explorer

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Tags:** `bigquery`, `public-data`, `eda`
> **Colab Advantage:** 🔗 Free access to 200+ public datasets via BigQuery

## 🎯 Goal
Explore **BigQuery public datasets** — discover, query, and analyze massive datasets (GitHub, Wikipedia, weather, NYC taxi, etc.) for free.

## 📝 Prompt Template
```
Using Colab MCP, create a BigQuery public data explorer.
1. List: Show popular public datasets with descriptions
2. Browse: Select a dataset, show schema and sample rows
3. Query: Run 5 interesting queries with visualizations
4. Join: Combine two public datasets for cross-analysis
5. Export: Download results as CSV/parquet for offline use
```

## 💻 Key Output
```python
# Popular Datasets: github_repos (3TB), wikipedia (20TB), noaa_gsod, crypto_ethereum
# Query: "Top 10 programming languages on GitHub by # of repos (2024)"
# → Python (28.3M), JavaScript (21.1M), TypeScript (12.4M)...
# Cost: $0.00 (first 1TB/month free)
```

## 🔗 Related: [BigQuery ML Pipeline](bigquery-ml-pipeline.md) · [BigQuery Dashboard](bigquery-dashboard.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
