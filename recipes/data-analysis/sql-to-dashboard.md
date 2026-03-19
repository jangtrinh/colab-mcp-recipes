# Recipe: SQL → Dashboard

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Data Analysis
> **Tags:** `sql`, `sqlite`, `dashboard`, `plotly`, `interactive`

## 🎯 Goal

Write SQL queries against a database (SQLite, CSV-as-SQL, or BigQuery), transform results with pandas, and build an **interactive dashboard** with Plotly — all inside a Colab notebook.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A data source — one of:
  - **CSV file** (will be loaded into SQLite)
  - **SQLite database file** on Google Drive
  - **BigQuery access** (requires Google Cloud project)

## 📝 Prompt Template

```
Using Colab MCP, create an interactive SQL dashboard notebook.

**Data Source:** [CSV_URL or "sample e-commerce dataset"]

1. **Database Setup**
   - Load CSV into SQLite in-memory database
   - Print table schema and row counts
   - Show sample queries to explore the data

2. **Analysis Queries** (write clean, commented SQL)
   - Total revenue by month
   - Top 10 products by sales volume
   - Customer segmentation (RFM analysis)
   - Year-over-year growth rates
   - Category performance breakdown

3. **Interactive Dashboard** (use Plotly)
   - Revenue trend line chart with hover details
   - Product category treemap
   - Geographic distribution map (if location data)
   - KPI cards (total revenue, avg order, customer count)
   - All charts should be interactive (zoom, hover, filter)

4. **Executive Summary**
   - Markdown cell with key findings
   - Recommendation bullets

Make each SQL query a separate cell with the query as a raw string
for readability. Use pd.read_sql() to execute.
```

## 🔄 What the Agent Does

1. **Creates notebook** with title "SQL Dashboard: [data source]"
2. **Loads data into SQLite** — handles CSV parsing, schema inference
3. **Writes 5+ SQL queries** — each in its own cell with comments
4. **Converts results** to DataFrames for visualization
5. **Builds Plotly charts** — interactive, zoomable, with hover info
6. **Adds KPI summary cards** using HTML/markdown
7. **Writes executive summary** based on actual query results

## 💻 Example Output

### Cell 1: Database Setup

```python
import sqlite3
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
from plotly.subplots import make_subplots

# Load CSV into SQLite
df = pd.read_csv("https://raw.githubusercontent.com/datasets/sample-ecommerce/main/orders.csv")
conn = sqlite3.connect(':memory:')
df.to_sql('orders', conn, index=False, if_exists='replace')

# Inspect schema
schema = pd.read_sql("PRAGMA table_info(orders)", conn)
row_count = pd.read_sql("SELECT COUNT(*) as total FROM orders", conn)

print(f"Table: orders | Rows: {row_count['total'][0]:,}")
print(f"\nSchema:")
print(schema[['name', 'type']].to_string(index=False))
```

### Cell 2: Monthly Revenue Query

```python
query_revenue = """
SELECT
    strftime('%Y-%m', order_date) AS month,
    COUNT(DISTINCT order_id)      AS total_orders,
    ROUND(SUM(revenue), 2)        AS total_revenue,
    ROUND(AVG(revenue), 2)        AS avg_order_value
FROM orders
GROUP BY month
ORDER BY month
"""

df_revenue = pd.read_sql(query_revenue, conn)

fig = px.line(df_revenue, x='month', y='total_revenue',
              title='Monthly Revenue Trend',
              labels={'total_revenue': 'Revenue (USD)', 'month': 'Month'},
              markers=True)
fig.update_layout(hovermode='x unified', template='plotly_dark')
fig.show()
```

### Cell 3: Top Products

```python
query_products = """
SELECT
    product_name,
    SUM(quantity)         AS units_sold,
    ROUND(SUM(revenue), 2) AS total_revenue,
    COUNT(DISTINCT order_id) AS order_count
FROM orders
GROUP BY product_name
ORDER BY total_revenue DESC
LIMIT 10
"""

df_products = pd.read_sql(query_products, conn)

fig = px.bar(df_products, x='total_revenue', y='product_name',
             orientation='h', color='units_sold',
             title='Top 10 Products by Revenue',
             labels={'total_revenue': 'Revenue (USD)'},
             color_continuous_scale='Viridis')
fig.update_layout(yaxis={'categoryorder': 'total ascending'},
                  template='plotly_dark')
fig.show()
```

### Cell 4: KPI Cards (HTML)

```python
from IPython.display import HTML

total_rev = df_revenue['total_revenue'].sum()
total_orders = df_revenue['total_orders'].sum()
avg_order = total_rev / total_orders

html = f"""
<div style="display:flex; gap:20px; margin:20px 0;">
  <div style="flex:1; padding:20px; background:#1a1a2e; border-radius:12px; text-align:center;">
    <div style="color:#888; font-size:14px;">Total Revenue</div>
    <div style="color:#00d4aa; font-size:32px; font-weight:bold;">${total_rev:,.0f}</div>
  </div>
  <div style="flex:1; padding:20px; background:#1a1a2e; border-radius:12px; text-align:center;">
    <div style="color:#888; font-size:14px;">Total Orders</div>
    <div style="color:#4da6ff; font-size:32px; font-weight:bold;">{total_orders:,}</div>
  </div>
  <div style="flex:1; padding:20px; background:#1a1a2e; border-radius:12px; text-align:center;">
    <div style="color:#888; font-size:14px;">Avg Order Value</div>
    <div style="color:#ff6b6b; font-size:32px; font-weight:bold;">${avg_order:,.2f}</div>
  </div>
</div>
"""
HTML(html)
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **BigQuery** | `"Connect to BigQuery project [ID], dataset [name]"` |
| **Multiple tables** | `"Load these CSVs as separate tables and JOIN them"` |
| **Date parameters** | `"Add date range filter variables at the top of the notebook"` |
| **Export dashboard** | `"Save all Plotly charts as interactive HTML files"` |
| **RFM segmentation** | `"Add customer RFM (Recency, Frequency, Monetary) analysis"` |

## 🔗 Related Recipes

- [CSV → Insights Report](csv-to-insights.md) — non-SQL alternative for EDA
- [Report Generator](../automation/report-generator.md) — schedule dashboard updates
- [Data Quality Check](../automation/data-quality-check.md) — validate before querying

---

← [Back to Catalog](../../README.md#-recipe-catalog)
