# Recipe: Scrape → Analyze → Report → Email

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Multi-MCP Chain
> **Tags:** `multi-mcp`, `automation`, `end-to-end`
> **Colab Advantage:** 🔗 Chain Colab MCP for the entire data pipeline

## 🎯 Goal

Build an **end-to-end automated pipeline** — scrape data, analyze it, generate a PDF report, and email it to stakeholders — all via AI agent.

## 📝 Prompt Template

```
Using Colab MCP, create a full automation pipeline:

1. [Scrape] Collect data from [SOURCE, e.g. "competitor pricing pages"]
   - BeautifulSoup + requests, handle pagination
   - Save raw data as CSV on Drive
2. [Analyze] Process and compute insights
   - Price changes, trends, anomalies
   - Generate charts (matplotlib/plotly)
3. [Report] Create PDF report
   - WeasyPrint: title, charts, tables, narrative
   - Professional formatting with branding
4. [Email] Send report via Gmail API
   - HTML email body with key highlights
   - Attach PDF report
   - CC team distribution list

Run this as a scheduled pipeline (daily/weekly).
```

## 💻 Key Output

```
🤖 Pipeline Executed:
1. ✅ Scraped 450 products from 3 competitor sites (3min)
2. ✅ Analysis: 23 price drops detected, avg -12%
3. ✅ Report: competitive_analysis_20260319.pdf (12 pages)
4. ✅ Email sent to team@company.com with PDF attachment
Total runtime: 5min 23s
```

## 🔗 Related: [Scheduled Scraper](../automation/scheduled-scraper.md) · [Report Generator](../automation/report-generator.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
