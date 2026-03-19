# Recipe: Customer Segmentation (RFM + K-Means)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `clustering`, `rfm`, `kmeans`, `marketing`
> **Colab Advantage:** 📦 sklearn + pandas pre-installed for instant clustering

## 🎯 Goal
Segment customers using **RFM analysis** (Recency, Frequency, Monetary) + K-Means clustering to identify VIPs, at-risk, and new customers.

## 📝 Prompt Template
```
Using Colab MCP, create a customer segmentation notebook.
**Data:** [CSV_URL with customer transactions or "generate e-commerce data"]
1. RFM Calculation: Compute Recency, Frequency, Monetary per customer
2. Distribution Analysis: Histograms and boxplots for each RFM metric
3. Clustering: K-Means with elbow method + silhouette analysis
4. Segment Profiles: Name and describe each cluster (VIP, Champion, At-Risk, etc.)
5. Visualization: 3D scatter plot (RFM axes), radar charts per segment
6. Actionable Insights: Marketing strategy per segment
7. Export: Segmented customer CSV + strategy report
```

## 💻 Key Output
```python
# 4 Segments identified (Silhouette Score: 0.62):
# Champions (12%): Recency=3d, Freq=28, Monetary=$4,200 — "Reward & retain"
# Loyal (25%): Recency=15d, Freq=12, Monetary=$1,800 — "Upsell premium"
# At-Risk (18%): Recency=90d, Freq=8, Monetary=$950 — "Win-back campaign"
# New (45%): Recency=5d, Freq=2, Monetary=$120 — "Nurture & onboard"
```

## 🔗 Related: [Recommendation System](recommendation-system.md) · [Market Basket Analysis](market-basket-analysis.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
