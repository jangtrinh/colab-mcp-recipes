# Recipe: BigQuery → Colab → Sheets

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Multi-MCP Chain
> **Tags:** `bigquery`, `colab`, `sheets`, `dashboard`
> **Colab Advantage:** 🔗 Native Google auth for all 3 services — seamless data flow

## 🎯 Goal

Chain **BigQuery + Colab + Sheets** — query enterprise data, analyze with ML on GPU, and publish results to a Sheets dashboard for non-technical stakeholders.

## 📝 Prompt Template

```
Using Colab MCP, create a full Google ecosystem pipeline:

1. [BigQuery] Query sales/analytics data (cost-aware, partitioned)
2. [Colab] Feature engineering + ML predictions on GPU
3. [Colab] Generate charts and executive summary
4. [Sheets] Write predictions + KPIs to dashboard Sheet
5. [Sheets] Apply conditional formatting and create charts
6. [Colab] Print public Sheet URL for stakeholder sharing
```

## 💻 Key Output

```
🤖 Pipeline Executed:
1. ✅ BigQuery: 2.3M rows queried ($0.02 cost)
2. ✅ Colab: XGBoost trained (AUC=0.91), 30K predictions generated
3. ✅ Charts: 6 visualizations created
4. ✅ Sheets: Dashboard updated at https://docs.google.com/spreadsheets/d/...
Total: 4min 12s
```

## 🔗 Related: [BigQuery ML Pipeline](../google-integration/bigquery-ml-pipeline.md) · [Sheets Dashboard](../google-integration/sheets-dashboard-updater.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
