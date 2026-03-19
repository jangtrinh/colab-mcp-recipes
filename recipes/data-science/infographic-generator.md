# Recipe: Infographic Generator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `infographic`, `pillow`, `design`, `automated`
> **Colab Advantage:** 📦 pillow + matplotlib for programmatic image creation

## 🎯 Goal
Generate **data-driven infographics** programmatically — auto-layout charts, stats, icons, and text into shareable social media images.

## 📝 Prompt Template
```
Using Colab MCP, create an infographic generator notebook.
**Data:** [CSV_URL or key stats as JSON]
**Style:** [modern | minimal | corporate]
1. Design: Create 1080×1920 canvas (Instagram story size)
2. Elements: Title, subtitle, 3-4 key stats with icons, chart, source
3. Theming: Color palette, custom fonts (Google Fonts via PIL)
4. Charts: Embed matplotlib/plotly charts as image regions
5. Batch: Generate 5 infographic variants (different layouts/colors)
6. Export: PNG + PDF to Drive
```

## 💻 Key Output
```python
from PIL import Image, ImageDraw, ImageFont
canvas = Image.new('RGB', (1080, 1920), '#1a1a2e')
draw = ImageDraw.Draw(canvas)
# Auto-generated infographic: "2024 Market Report"
# 4 KPI blocks + trend chart + company branding
canvas.save('infographic.png')
```

## 🔗 Related: [Report Generator](../automation/report-generator.md) · [Presentation Slides](presentation-slides.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
