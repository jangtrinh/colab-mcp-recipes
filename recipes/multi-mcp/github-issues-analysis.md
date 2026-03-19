# Recipe: GitHub Issues → Analysis Notebook

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Multi-MCP Chain
> **Tags:** `github`, `colab`, `analytics`, `issue-tracker`
> **Colab Advantage:** 🔗 Chain GitHub MCP + Colab MCP for automated project health monitoring

## 🎯 Goal

Chain **GitHub MCP + Colab MCP** — pull issues/PRs from a repository, analyze patterns, and generate an interactive project health dashboard.

## 📝 Prompt Template

```
Using GitHub MCP (data source) and Colab MCP (analysis):

1. [GitHub] Fetch: All issues, PRs, comments from [REPO]
2. [Colab] Clean: Parse labels, assignees, timelines
3. [Colab] Analyze:
   - Issue velocity (opened vs closed per week)
   - Average time to close / first response
   - Top contributors by PRs merged
   - Label distribution (bugs vs features vs docs)
   - Stale issue detection (>30 days without activity)
4. [Colab] Visualize: Interactive Plotly dashboard
5. [Colab] Report: Markdown health report
6. [GitHub] Action: Comment summary on tracking issue
```

## 💻 Key Output

```
🤖 Analysis Complete:
- 342 issues analyzed (last 90 days)
- Issue velocity: +12 opened/week, +15 closed/week (healthy ✅)
- Avg resolution time: 4.2 days
- Stale issues: 23 flagged for cleanup
- Top contributor: @jangtrinh (45 PRs merged)
```

## 🔗 Related: [GitHub Repo Analyzer](../utility/github-repo-analyzer.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
