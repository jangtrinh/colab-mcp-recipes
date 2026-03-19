# Recipe: Algorithm Visualizer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `sorting`, `search`, `animation`, `education`
> **Colab Advantage:** 📦 matplotlib animation renders inline with no extra setup

## 🎯 Goal
**Visualize algorithms** step-by-step — sorting (bubble, merge, quick), searching (binary, BFS, DFS), and pathfinding with animated diagrams.

## 📝 Prompt Template
```
Using Colab MCP, create an algorithm visualizer notebook.
1. Sorting: Animate bubble sort, merge sort, quicksort (bar chart race)
2. Searching: Binary search tree traversal with node highlighting
3. Graph: BFS vs DFS animation on a graph
4. Pathfinding: A* / Dijkstra on a grid with obstacle avoidance
5. Comparison: Side-by-side speed comparison with step counter
6. Interactive: Student inputs array → sees sort animation
```

## 💻 Key Output
```python
from matplotlib.animation import FuncAnimation
# Bubble Sort: 45 swaps, 100 comparisons (O(n²))
# Merge Sort: 28 merges, 67 comparisons (O(n log n))
# Visual: animated bar chart showing elements moving into sorted order
```

## 🔗 Related: [Tutorial Generator](tutorial-generator.md) · [Code Explainer](code-explainer.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
