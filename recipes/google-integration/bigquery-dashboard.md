# Recipe: BigQuery → Plotly Dashboard

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `bigquery`, `plotly`, `dashboard`
> **Colab Advantage:** 🔗 BQ auth + plotly pre-installed for interactive viz

## 🎯 Goal
Query **BigQuery** and create interactive **Plotly dashboards** — real-time analytics on warehouse-scale data.

## 📝 Prompt Template
```
Using Colab MCP, create a BigQuery to Plotly dashboard.
1. Auth to BigQuery, run analytical queries
2. Create interactive charts: line, bar, scatter, heatmap
3. Build multi-panel dashboard layout with subplots
4. Add dropdown filters for dimensions
5. Export: Standalone HTML dashboard
```

## 💻 Key Output
```python
import plotly.graph_objects as go
from google.cloud import bigquery
df = client.query(query).to_dataframe()
fig = make_subplots(rows=2, cols=2, subplot_titles=[...])
# Generated 4-panel interactive dashboard from 1.2M BQ rows
```

## 🔗 Related: [BigQuery ML Pipeline](bigquery-ml-pipeline.md) · [Interactive Dashboard](../data-science/interactive-dashboard.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
