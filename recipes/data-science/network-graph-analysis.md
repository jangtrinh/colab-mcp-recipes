# Recipe: Network Graph Analysis

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `networkx`, `graph`, `social`, `community`
> **Colab Advantage:** 📦 networkx + matplotlib pre-installed

## 🎯 Goal
Analyze **network/graph data** — social networks, citation graphs, knowledge graphs — with community detection, centrality metrics, and visualization.

## 📝 Prompt Template
```
Using Colab MCP, create a network analysis notebook.
**Data:** [edge list CSV or "generate social network data"]
1. Build Graph: Load nodes and edges into NetworkX
2. Metrics: Degree distribution, clustering coefficient, diameter
3. Centrality: PageRank, betweenness, closeness (identify key nodes)
4. Community Detection: Louvain, Girvan-Newman algorithms
5. Visualization: Force-directed layout with community colors
6. Path Analysis: Shortest paths, influence propagation
7. Export: Graph metrics CSV + interactive visualization (pyvis)
```

## 💻 Key Output
```python
import networkx as nx
G = nx.read_edgelist("social_network.csv", delimiter=",")
# Nodes: 1,200 | Edges: 8,450 | Avg Degree: 14.1
# Communities detected: 6 (modularity: 0.73)
# Top influencer: node_42 (PageRank: 0.034, Betweenness: 0.089)
```

## 🔗 Related: [Customer Segmentation](customer-segmentation.md) · [Embedding Generator](../generative-ai/embedding-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
