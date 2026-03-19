# Recipe: Animated Chart (matplotlib animation)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `animation`, `matplotlib`, `gif`, `video`
> **Colab Advantage:** 📦 matplotlib + ffmpeg available for rendering animations

## 🎯 Goal
Create **animated data visualizations** — racing bar charts, evolving scatter plots, and animated time series for presentations and social media.

## 📝 Prompt Template
```
Using Colab MCP, create an animated chart notebook.
**Data:** [CSV_URL or "generate country GDP data over time"]
1. Bar Chart Race: Animated horizontal bars showing ranking changes over time
2. Scatter Animation: Moving dots with trails (like Gapminder)
3. Time Series Animation: Line chart that draws itself progressively
4. Heatmap Animation: Evolving heatmap over time periods
5. Export: GIF + MP4 to Drive. Show inline with HTML5 video.
```

## 💻 Key Output
```python
from matplotlib.animation import FuncAnimation
anim = FuncAnimation(fig, update, frames=len(years), interval=200)
anim.save('bar_race.gif', writer='pillow', fps=10)
# 30-frame animation rendered in 8s | Exported as GIF + MP4
```

## 🔗 Related: [Interactive Dashboard](interactive-dashboard.md) · [Report Generator](../automation/report-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
