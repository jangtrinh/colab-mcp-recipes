# Recipe: Market Basket Analysis

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `apriori`, `association-rules`, `retail`
> **Colab Advantage:** 📦 pandas pre-installed for transaction data processing

## 🎯 Goal
Discover **product associations** — "customers who buy X also buy Y" — using Apriori algorithm for cross-selling, store layout, and promotions.

## 📝 Prompt Template
```
Using Colab MCP, create a market basket analysis notebook.
**Data:** [transaction CSV or "generate sample grocery transactions"]
1. Install mlxtend. Transform data to basket format.
2. Apriori: Find frequent itemsets (min_support=0.01)
3. Association Rules: Generate rules (confidence, lift, conviction)
4. Top Rules: Filter lift > 2, confidence > 0.5
5. Visualization: Network graph of product associations, heatmap
6. Business Application: Bundle recommendations, shelf placement
7. Export: Rules CSV sorted by lift
```

## 💻 Key Output
```python
from mlxtend.frequent_patterns import apriori, association_rules
rules = association_rules(frequent_itemsets, metric="lift", min_threshold=2)
# Top Rule: {bread, butter} → {milk} (lift=3.2, confidence=0.78)
# "78% of bread+butter buyers also buy milk — place them together"
```

## 🔗 Related: [Customer Segmentation](customer-segmentation.md) · [Recommendation System](recommendation-system.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
