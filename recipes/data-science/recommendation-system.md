# Recipe: Recommendation System

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Tags:** `collaborative`, `content-based`, `matrix-factorization`
> **Colab Advantage:** 📦 sklearn + scipy pre-installed for similarity computations

## 🎯 Goal
Build a **recommendation engine** — suggest products, movies, or content using collaborative filtering, content-based, or hybrid approaches.

## 📝 Prompt Template
```
Using Colab MCP, create a recommendation system notebook.
**Data:** [MovieLens | CSV with user-item-rating columns]
1. Data: Load ratings, show sparsity, user/item stats
2. Collaborative Filtering: User-based and item-based KNN
3. Matrix Factorization: SVD decomposition (surprise library)
4. Content-Based: TF-IDF similarity on item features
5. Hybrid: Weighted blend of collaborative + content-based
6. Evaluate: RMSE, precision@K, recall@K, diversity, novelty
7. Demo: Get top-10 recommendations for a user
```

## 💻 Key Output
```python
from surprise import SVD, Dataset, accuracy
algo = SVD(n_factors=100, n_epochs=20)
# RMSE: 0.87 | Precision@10: 0.76 | Recall@10: 0.42
# User 42 recommendations: ["Inception", "Dark Knight", "Interstellar", ...]
```

## 🔗 Related: [Customer Segmentation](customer-segmentation.md) · [Embedding Generator](../generative-ai/embedding-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
