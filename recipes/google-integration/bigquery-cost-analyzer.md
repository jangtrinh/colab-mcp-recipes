# Recipe: BigQuery Cost Analyzer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `bigquery`, `cost`, `optimization`
> **Colab Advantage:** 🔗 Native BQ access — analyze your BQ spending patterns

## 🎯 Goal
Audit **BigQuery costs** — identify expensive queries, optimize table structures, and reduce monthly spend.

## 📝 Prompt Template
```
Using Colab MCP, create a BigQuery cost analyzer notebook.
1. Auth to BigQuery, access INFORMATION_SCHEMA
2. Query History: Analyze last 30 days of query jobs
3. Cost Breakdown: By user, project, dataset, table
4. Expensive Queries: Top 20 by bytes processed
5. Optimization Tips: Partitioning, clustering, materialized views
6. Slot Usage: Concurrent queries, peak hours
7. Report: Cost trend chart, savings recommendations
```

## 💻 Key Output
```python
# Monthly BQ cost: $342.15 (5.2 TB processed)
# Top expensive query: $45.20 (SELECT * from large_table — full scan!)
# Recommendation: Add partition on date → estimated savings: 60%
```

## 🔗 Related: [BigQuery ML Pipeline](bigquery-ml-pipeline.md) · [BigQuery Public Datasets](bigquery-public-datasets.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
