# Recipe: Dataset Deduplication (Fuzzy)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `dedup`, `fuzzy-matching`, `data-cleaning`
> **Colab Advantage:** 🔒 Sandboxed + 📦 Pre-installed pandas for data processing

## 🎯 Goal
Find and remove **duplicate records** using fuzzy matching — handle typos, abbreviations, and inconsistent formatting in names, addresses, and products.

## 📝 Prompt Template
```
Using Colab MCP, create a deduplication notebook.
**Data:** [CSV_URL or "generate messy customer data"]
1. Install rapidfuzz, dedupe. Load dataset.
2. Exact: Find exact duplicates (hash-based)
3. Fuzzy: Find near-duplicates using string similarity
4. Block: Blocking strategy for large datasets (reduce comparisons)
5. Review: Show duplicate pairs with similarity scores
6. Merge: Consolidate duplicates (keep most complete record)
7. Report: Dedup stats, saved storage, quality improvement
```

## 💻 Key Output
```python
# Dataset: 50,000 customer records
# Exact duplicates: 234 (0.5%)
# Fuzzy matches: 1,847 pairs (3.7%) — threshold >85% similarity
# Examples: "John Smith" ↔ "Jon Smth" (92%), "123 Main St" ↔ "123 Main Street" (95%)
# After dedup: 47,919 unique records (saved 4.2%)
```

## 🔗 Related: [Data Quality Check](../automation/data-quality-check.md) · [PII Detector](pii-detector.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
