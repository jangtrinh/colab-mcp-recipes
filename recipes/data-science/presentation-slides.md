# Recipe: Presentation Slides (reveal.js)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `slides`, `reveal.js`, `presentation`
> **Colab Advantage:** ⚡ Generate and serve slides from cloud without any local tools

## 🎯 Goal
Auto-generate **presentation slides** from data — create reveal.js HTML presentations with embedded charts and key insights.

## 📝 Prompt Template
```
Using Colab MCP, create a slide generator notebook.
**Topic:** [TOPIC or "generate from analysis results"]
1. Generate: Create 10-15 slides (title, content, charts, summary)
2. Design: Dark theme, code highlighting, transitions
3. Charts: Embed plotly charts as interactive slides
4. Speaker Notes: Add presenter notes per slide
5. Export: HTML (self-contained) + PDF to Drive
6. Serve: Preview via ngrok URL
```

## 💻 Key Output
```python
# Generated 12 slides: Title, Agenda, 8 content slides, Q&A, Thank You
# Embedded 4 interactive plotly charts
# Exported: presentation.html (2.1MB, self-contained)
```

## 🔗 Related: [Report Generator](../automation/report-generator.md) · [Infographic Generator](infographic-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
