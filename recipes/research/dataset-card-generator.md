# Recipe: Dataset Card Generator

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Tags:** `dataset`, `documentation`, `huggingface`
> **Colab Advantage:** ⚡ Instant data profiling with pandas pre-installed

## 🎯 Goal
Auto-generate **dataset documentation** (HuggingFace-style dataset cards) — schema, statistics, sample data, bias analysis, and usage examples.

## 📝 Prompt Template
```
Using Colab MCP, create a dataset card generator.
**Dataset:** [CSV_URL or HuggingFace dataset name]
1. Profile: Shape, dtypes, missing values, distributions
2. Schema: Column descriptions, data types, value ranges
3. Sample: Show 5 representative rows
4. Statistics: Summary stats, correlations, class balance
5. Bias Check: Demographic distribution, representation gaps
6. Usage: Example code for loading and using
7. Export: Generate dataset_card.md (HuggingFace format)
```

## 💻 Key Output
```markdown
# Dataset Card: Customer Reviews
- **Size:** 50,000 rows, 8 columns
- **Split:** Train (40K), Validation (5K), Test (5K)
- **Balance:** Positive 52%, Negative 35%, Neutral 13%
- **Languages:** English (92%), Spanish (5%), French (3%)
```

## 🔗 Related: [Literature Review](literature-review.md) · [ArXiv Summarizer](arxiv-summarizer.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
