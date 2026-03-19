# Recipe: Geographic Data Visualization

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `folium`, `geopandas`, `maps`, `choropleth`
> **Colab Advantage:** 📦 matplotlib/plotly pre-installed; folium renders beautifully in notebooks

## 🎯 Goal
Create **interactive maps** — choropleth maps, heatmaps, marker clusters, and route visualizations from geographic data.

## 📝 Prompt Template
```
Using Colab MCP, create a geographic visualization notebook.
**Data:** [CSV_URL with lat/lon or country/state columns]
1. Install folium, geopandas. Load geographic dataset.
2. Marker Map: Plot individual points with popups
3. Choropleth: Color regions by metric (GDP, population, sales)
4. Heatmap: Density visualization of point data
5. Marker Clusters: Handle 10K+ points efficiently
6. Routes: Draw paths between locations
7. Export: Save as interactive HTML + static PNG
```

## 💻 Key Output
```python
import folium
m = folium.Map(location=[20, 0], zoom_start=2)
folium.Choropleth(geo_data="countries.geojson", data=df,
    columns=["country", "gdp"], key_on="feature.properties.name",
    fill_color="YlOrRd").add_to(m)
m  # Interactive map with GDP by country
```

## 🔗 Related: [Satellite Classification](../cv/satellite-classification.md) · [Interactive Dashboard](interactive-dashboard.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
