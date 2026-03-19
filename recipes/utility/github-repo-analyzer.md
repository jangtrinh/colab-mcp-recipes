# Recipe: GitHub Repo Analyzer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `github`, `api`, `analytics`, `visualization`
> **Colab Advantage:** ⚡ Free cloud Python — analyze any public repo without API rate limit issues

## 🎯 Goal
Analyze **GitHub repositories** — commit patterns, contributor stats, issue trends, and code quality metrics via the GitHub API.

## 📝 Prompt Template
```
Using Colab MCP, create a GitHub repo analyzer notebook.
**Repo:** [OWNER/REPO or "analyze a popular open-source project"]
1. API Setup: Connect to GitHub REST/GraphQL API
2. Activity: Commit frequency, PR merge time, issue response time
3. Contributors: Top contributors, contribution distribution (Gini)
4. Code: Language breakdown, file size distribution
5. Trends: Stars/forks over time, release frequency
6. Health: Bus factor, stale issues, PR bottleneck
7. Report: Formatted repo health card + charts
```

## 💻 Key Output
```python
import requests
stats = requests.get(f"https://api.github.com/repos/{owner}/{repo}").json()
# Stars: 45.2K | Forks: 8.9K | Open Issues: 234
# Bus Factor: 3 (top 3 contributors = 68% of commits)
# Avg PR merge time: 2.4 days | Issue response: 18 hours
```

## 🔗 Related: [Data Quality Check](../automation/data-quality-check.md) · [Report Generator](../automation/report-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
