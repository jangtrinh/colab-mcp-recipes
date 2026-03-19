# Recipe: Paper Reproducer

> **Difficulty:** 🔴 Advanced · **Time:** ~30 min · **Category:** Research
> **Tags:** `paper`, `reproduction`, `arxiv`, `ml`, `verification`

## 🎯 Goal

Given an ML paper (arXiv link, title, or key claims), **reproduce the core experiments** on Colab — verify reported results, create comparison tables, and document discrepancies.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- An arXiv paper URL or title
- GPU runtime (most ML papers require GPU)

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, reproduce the key results from this paper:

**Paper:** [ARXIV_URL or TITLE]

1. **Paper Summary Cell** (markdown)
   - Title, authors, year
   - Key contribution (1 paragraph)
   - Main claims/results to reproduce

2. **Environment Setup**
   - Install required libraries from the paper
   - Pin exact versions where specified
   - Check if official code repo exists, clone if available

3. **Dataset**
   - Download the exact dataset used in the paper
   - Apply the same preprocessing/splits described
   - Verify dataset statistics match paper's Table 1

4. **Reproduce Core Experiment**
   - Implement the main model/algorithm as described
   - Use the same hyperparameters from the paper
   - Train and evaluate using paper's protocol

5. **Results Comparison**
   - Create a table: Paper's results vs Our results
   - Calculate percentage difference
   - Flag any significant discrepancies (>2%)

6. **Analysis**
   - What reproduced successfully?
   - What didn't match and possible reasons
   - Computational resources comparison (paper vs Colab)

Use the paper's exact evaluation metrics and protocols.
Document every deviation from the paper's methodology.
```

## 🔄 What the Agent Does

1. **Reads the paper** (via URL or known context)
2. **Searches for official code** on GitHub
3. **Creates structured notebook** with paper metadata
4. **Downloads datasets** matching the paper
5. **Implements/runs the experiments** with same hyperparameters
6. **Builds comparison tables** — paper vs reproduction
7. **Documents discrepancies** and possible causes

## 💻 Example Output

### Cell 1: Paper Summary

```markdown
## 📄 Paper Reproduction Report

**Title:** Attention Is All You Need
**Authors:** Vaswani et al. (2017)
**ArXiv:** https://arxiv.org/abs/1706.03762

### Key Claims to Reproduce
1. Transformer achieves 28.4 BLEU on WMT 2014 EN-DE translation
2. Training takes 3.5 days on 8 P100 GPUs
3. Self-attention is computationally cheaper than recurrence for typical sequence lengths

### Scope for Colab
- ⚠️ Full reproduction requires 8 GPUs × 3.5 days
- ✅ We'll reproduce on a **scaled-down version** (fewer layers, smaller dataset subset)
- ✅ We'll verify the architecture and relative performance claims
```

### Cell 2: Results Comparison

```python
comparison = pd.DataFrame({
    'Metric': ['BLEU (EN-DE)', 'BLEU (EN-FR)', 'Params (M)', 'Training Time'],
    'Paper': ['28.4', '41.0', '65M', '3.5 days (8×P100)'],
    'Ours (Colab)': ['26.1', '—', '65M', '~4h (1×T4, subset)'],
    'Match?': ['⚠️ -2.3 (expected: fewer resources)', '—', '✅ Exact', '⚠️ Scaled down']
})

print(comparison.to_markdown(index=False))
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **With official code** | `"Clone [GITHUB_URL] and run their eval script"` |
| **Ablation study** | `"Also reproduce Table 3 ablation experiments"` |
| **Different dataset** | `"Test same method on [ALTERNATIVE_DATASET]"` |
| **Lighter version** | `"Create a scaled-down version that runs in <1 hour on T4"` |

## 🔗 Related Recipes

- [Literature Review](literature-review.md) — find papers to reproduce
- [Experiment Journal](experiment-journal.md) — track reproduction attempts
- [Quick Fine-tune](../ml-training/quick-finetune.md) — fine-tune reproduced models

---

← [Back to Catalog](../../README.md#-recipe-catalog)
