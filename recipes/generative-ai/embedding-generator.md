# Recipe: Embedding Generator (Batch)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** LLMs
> **Tags:** `embeddings`, `sentence-transformers`, `vector-search`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — batch embedding of 100K+ texts at 3000+ texts/sec

## 🎯 Goal

Generate **text embeddings** at scale — create dense vector representations for semantic search, clustering, and recommendation systems.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a batch embedding notebook.

**Data:** [CSV with text column | "sample product descriptions"]
**Model:** [all-MiniLM-L6-v2 | text-embedding-3-small | gte-large]

1. Setup: Install sentence-transformers. Load model on GPU.
2. Generate: Embed entire dataset, show progress bar
3. Analysis: Embedding space visualization (t-SNE / UMAP)
4. Search: Semantic search demo (query → top-10 similar)
5. Clustering: K-Means on embeddings, label clusters
6. Export: Save embeddings as numpy array + ChromaDB
7. Benchmark: Models compared (speed, quality, dimensions)
```

## 💻 Key Output

```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("all-MiniLM-L6-v2", device="cuda")
embeddings = model.encode(texts, batch_size=256, show_progress_bar=True)
# 100,000 texts embedded in 33s (3,030 texts/sec on T4)
# Dimensions: 384 per vector
```

## 🔗 Related: [RAG Pipeline](rag-pipeline.md) · [Customer Segmentation](../data-science/customer-segmentation.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
