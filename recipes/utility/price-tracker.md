# Recipe: Price Tracker & Alert

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `scraping`, `alert`, `monitoring`, `price`
> **Colab Advantage:** ⚡ Cloud-based — runs without your computer being on

## 🎯 Goal
Track **product prices** across websites — detect drops, visualize history, and get alerts when prices hit your target.

## 📝 Prompt Template
```
Using Colab MCP, create a price tracker notebook.
**URLs:** [PRODUCT_URLS or "demo with Amazon/eBay products"]
1. Scrape: Extract current prices from product pages
2. Store: Append to Google Sheet (historical tracking)
3. Compare: Current vs historical prices, detect drops
4. Alert: Send email/Slack when price < threshold
5. Visualization: Price history chart with trend line
6. Schedule: Instructions for daily auto-run
```

## 💻 Key Output
```python
# Tracked 15 products across 3 sites
# Price drops detected: MacBook Pro ($1,799 → $1,649), AirPods ($179 → $149)
# Alert sent for 2 products below threshold ✅
```

## 🔗 Related: [Scheduled Scraper](../automation/scheduled-scraper.md) · [Report Generator](../automation/report-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
