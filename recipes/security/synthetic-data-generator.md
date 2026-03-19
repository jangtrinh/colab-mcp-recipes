# Recipe: Synthetic Data Generator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `synthetic`, `faker`, `privacy`, `testing`
> **Colab Advantage:** 🔒 Sandboxed — generate sensitive-looking data safely in isolation

## 🎯 Goal
Generate **realistic synthetic data** — for testing, demos, and ML training without exposing real customer/user data.

## 📝 Prompt Template
```
Using Colab MCP, create a synthetic data generator notebook.
1. Install faker, sdv. Define schema with constraints.
2. Tabular: Generate customer, transaction, product tables with relationships
3. Time Series: Synthetic metrics with seasonal patterns
4. Text: Fake reviews, emails, support tickets
5. Quality: Compare synthetic vs real data distributions
6. Privacy: Differential privacy guarantees
7. Export: CSV/Parquet with configurable row counts (1K to 1M)
```

## 💻 Key Output
```python
from faker import Faker
from sdv.tabular import GaussianCopula
# Generated 100K synthetic customer records
# Statistical similarity to real data: 94.2% (KS test pass)
# Privacy: No real PII present ✅
```

## 🔗 Related: [PII Detector](pii-detector.md) · [Data Quality Check](../automation/data-quality-check.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
