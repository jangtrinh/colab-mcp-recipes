# Recipe: Slack Alert → Colab Investigation

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** Multi-MCP Chain
> **Tags:** `slack`, `colab`, `monitoring`, `incident-response`
> **Colab Advantage:** 🔗 Chain Slack MCP + Colab MCP for automated incident investigation

## 🎯 Goal

Chain **Slack MCP + Colab MCP** — when an alert fires in Slack, automatically spin up a Colab investigation notebook that analyzes the issue and posts findings back.

## 📝 Prompt Template

```
Using Slack MCP (trigger) and Colab MCP (investigation):

1. [Slack] Monitor: Watch #alerts channel for error notifications
2. [Colab] Investigate: Based on alert type, run appropriate analysis
   - Database alert → Query error logs, find root cause
   - Performance alert → Profile response times, identify bottleneck
   - ML alert → Check model metrics, data drift detection
3. [Colab] Diagnosis: Generate root cause analysis with evidence
4. [Colab] Charts: Visualize the anomaly vs normal baseline
5. [Slack] Report: Post investigation summary + charts to #incidents
6. [Slack] Thread: Tag on-call engineer with severity assessment
```

## 💻 Key Output

```
🤖 Incident Investigation:
Alert: "API response time >5s for /api/search" (#alerts, 07:15 UTC)
━━━━━━━━━━━━━━━━━━━━━━━━━━
1. ✅ Pulled 2h of access logs (8,400 requests)
2. ✅ Root cause: Database query timeout (avg 4.2s, P99: 8.1s)
3. ✅ Identified: Missing index on `orders.created_at`
4. ✅ Posted to #incidents: Summary + response time chart
5. ✅ Tagged @oncall: Severity P2, suggested fix: CREATE INDEX
```

## 🔗 Related: [Log File Analyzer](../security/log-file-analyzer.md) · [URL Health Checker](../utility/url-health-checker.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
