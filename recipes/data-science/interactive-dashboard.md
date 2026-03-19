# Recipe: Interactive Dashboard (Plotly Dash)

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Tags:** `plotly`, `dash`, `interactive`, `dashboard`
> **Colab Advantage:** 📦 plotly pre-installed; Dash tunnel via ngrok

## 🎯 Goal
Build an **interactive web dashboard** inside Colab — with filters, dropdowns, and real-time charts accessible via public URL.

## 📝 Prompt Template
```
Using Colab MCP, create an interactive dashboard notebook.
**Data:** [CSV_URL or "generate sample sales data"]
1. Setup: Install dash, jupyter-dash. Load data.
2. Layout: Build dashboard with
   - KPI cards (total revenue, orders, avg value)
   - Date range filter
   - Category dropdown
   - Line chart (trend), bar chart (by category), pie chart (split)
3. Callbacks: Wire up interactive filtering
4. Styling: Dark theme with custom CSS
5. Deploy: Serve via ngrok for public access
6. Export: Screenshot + standalone HTML
```

## 💻 Key Output
```python
from jupyter_dash import JupyterDash
import dash_core_components as dcc
app = JupyterDash(__name__)
# Dashboard running at https://xxxx.ngrok.io
# Interactive: select date range → all charts update in real-time
```

## 🔗 Related: [SQL → Dashboard](../data-analysis/sql-to-dashboard.md) · [Report Generator](../automation/report-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
