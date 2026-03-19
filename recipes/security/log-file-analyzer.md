# Recipe: Log File Analyzer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `logs`, `parsing`, `monitoring`, `pattern-matching`
> **Colab Advantage:** 🔒 Sandboxed — safely analyze production logs without local exposure

## 🎯 Goal
Parse and analyze **log files** — extract patterns, detect errors, visualize traffic, and generate incident reports from server logs.

## 📝 Prompt Template
```
Using Colab MCP, create a log analyzer notebook.
**Logs:** [LOG_FILE_URL or "generate sample Apache/Nginx access logs"]
1. Parse: Extract timestamp, IP, method, URL, status, response time
2. Analysis: Request count by hour, top URLs, status code distribution
3. Errors: Filter 4xx/5xx, group by error type, find root causes
4. Security: Detect suspicious IPs, brute force attempts, SQL injection
5. Performance: Slowest endpoints, P50/P95/P99 response times
6. Visualization: Traffic heatmap, error timeline, geographic map of IPs
7. Alert Rules: Define thresholds, flag anomalies
```

## 💻 Key Output
```python
import pandas as pd
# Parsed 1.2M log lines (4.3 GB) in 45s
# Error rate: 2.3% (427 5xx errors in last 24h)
# Top error: /api/search → 500 (database timeout, 142 occurrences)
# Suspicious: IP 198.51.100.42 — 8,400 requests in 1 hour (rate limit!)
```

## 🔗 Related: [URL Health Checker](../utility/url-health-checker.md) · [Anomaly Detection](../data-science/anomaly-detection.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
