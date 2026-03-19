# Recipe: Text Summarization (LLM)

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** NLP
> **Tags:** `summarization`, `llm`, `transformers`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — summarization models run 20x faster on GPU

## 🎯 Goal

Summarize **long documents, articles, and papers** — extractive and abstractive summarization with length control and quality evaluation.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a text summarization notebook.

1. Setup: Load facebook/bart-large-cnn on GPU
2. Demo: Summarize 5 articles (input → summary, with length comparison)
3. Methods: Compare extractive vs abstractive summarization
4. Controls: min_length, max_length, num_beams, length_penalty
5. Evaluation: ROUGE scores (ROUGE-1, ROUGE-2, ROUGE-L)
6. Batch: Summarize entire CSV column of articles
7. Long Documents: Chunk + summarize + merge strategy
8. Export: Save summaries to CSV
```

## 💻 Key Output

```python
from transformers import pipeline
summarizer = pipeline("summarization", model="facebook/bart-large-cnn", device=0)
summary = summarizer(article, max_length=150, min_length=40)
# Input: 2,847 words → Summary: 142 words (95% reduction)
# ROUGE-L: 0.42
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Multi-doc** | `"Summarize 10 related articles into one summary"` |
| **Bullet points** | `"Output as 5 bullet points"` |
| **LLM-based** | `"Use Llama 3 for higher quality summarization"` |

## 🔗 Related: [Run Llama](run-llama.md) · [Literature Review](../research/literature-review.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
