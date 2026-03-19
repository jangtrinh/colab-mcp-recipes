# Recipe: Form Responses Analyzer

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `forms`, `sheets`, `survey`, `analysis`
> **Colab Advantage:** 🔗 Google Forms responses auto-populate Sheets — direct access

## 🎯 Goal
Analyze **Google Forms survey responses** — sentiment analysis, response patterns, cross-tabulations, and visual summaries.

## 📝 Prompt Template
```
Using Colab MCP, create a form response analyzer notebook.
**Sheet URL:** [RESPONSES_SHEET_URL]
1. Load form responses from linked Google Sheet
2. Clean: Handle empty responses, standardize formats
3. Analysis: Response counts, Likert scale averages, free-text themes
4. Cross-tabs: Break down responses by demographic groups
5. Visualization: Bar charts per question, satisfaction heatmap
6. Word Cloud: Visualize open-ended responses
7. Export: Summary report + cleaned data to new Sheet tab
```

## 💻 Key Output
```python
# Analyzed 342 survey responses (12 questions)
# Satisfaction score: 4.2/5.0 (84%)
# Top theme in open responses: "faster delivery" (mentioned 47 times)
# Cross-tab: Students rate 4.5/5 vs Professionals 3.9/5
```

## 🔗 Related: [Sheets Analysis](sheets-analysis.md) · [Text Mining](../data-science/text-mining-wordcloud.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
