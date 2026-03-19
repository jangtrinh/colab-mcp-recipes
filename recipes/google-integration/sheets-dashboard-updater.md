# Recipe: Sheets Dashboard Updater

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `sheets`, `charts`, `scheduled`
> **Colab Advantage:** 🔗 Google auth + scheduling for automated Sheet updates

## 🎯 Goal
**Auto-update** Google Sheets dashboard — compute metrics from raw data, update summary tables, and refresh charts on a schedule.

## 📝 Prompt Template
```
Using Colab MCP, create a Sheets dashboard updater.
1. Connect to Google Sheet with raw data
2. Compute: KPIs, trends, rankings from latest data
3. Update: Write computed metrics to dashboard tab
4. Format: Apply conditional formatting via API
5. Schedule: Print instructions for daily/weekly auto-run
```

## 💻 Key Output
```python
# Updated "Dashboard" tab: 8 KPI cells, 3 summary tables
# Applied conditional formatting: green >target, red <target
# Last update: 2026-03-19 07:30 UTC
```

## 🔗 Related: [Sheets Analysis](sheets-analysis.md) · [Report Generator](../automation/report-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
