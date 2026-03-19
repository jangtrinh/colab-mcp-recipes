# Recipe: URL Health Checker

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `monitoring`, `uptime`, `http`, `health`
> **Colab Advantage:** ⚡ Cloud-based checks — run from Google's network for real-world latency

## 🎯 Goal
Check **URL health** at scale — monitor uptime, response times, SSL certificates, redirects, and status codes for a list of URLs.

## 📝 Prompt Template
```
Using Colab MCP, create a URL health checker notebook.
**URLs:** [CSV_OF_URLS or "check my website and its linked pages"]
1. Check: HTTP status, response time, SSL validity, redirect chains
2. Crawl: Discover all internal links from seed URL
3. Broken Links: Find 404s and dead pages
4. Performance: Response time histogram, slowest pages
5. SSL: Certificate expiry warning (< 30 days)
6. Report: Health score per URL, exportable status page
```

## 💻 Key Output
```python
import requests, concurrent.futures
# Checked 150 URLs in 8.2s (concurrent)
# ✅ Healthy: 142 | ⚠️ Slow (>2s): 5 | ❌ Broken: 3
# SSL expiring soon: example.com (12 days remaining)
```

## 🔗 Related: [Scheduled Scraper](../automation/scheduled-scraper.md) · [GitHub Repo Analyzer](github-repo-analyzer.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
