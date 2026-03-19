# Recipe: Sentiment Analysis Pipeline

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** NLP
> **Tags:** `sentiment`, `nlp`, `transformers`, `pipeline`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — batch inference on 10K+ texts in seconds

## 🎯 Goal

Build a **production-ready sentiment analysis pipeline** — analyze customer reviews, social media posts, or survey responses at scale with pretrained models, no training needed.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a sentiment analysis pipeline notebook.

**Data:** [CSV_URL or "generate 100 sample product reviews"]

1. Setup: Install transformers, load sentiment-analysis pipeline on GPU
2. Quick Demo: Analyze 10 sample texts, show sentiment + confidence
3. Batch Analysis: Process entire dataset
   - Add sentiment label and score columns
   - Handle long texts (truncation strategy)
4. Visualization:
   - Sentiment distribution (positive/negative/neutral pie chart)
   - Confidence score histogram
   - Sentiment over time (if date column exists)
   - Word clouds per sentiment category
5. Export: Save annotated dataset as CSV
   - Print summary statistics
```

## 💻 Key Output

```python
from transformers import pipeline
analyzer = pipeline("sentiment-analysis", device=0)  # GPU

results = analyzer(["Great product!", "Terrible service", "It's okay"])
# [{'label': 'POSITIVE', 'score': 0.9998},
#  {'label': 'NEGATIVE', 'score': 0.9994},
#  {'label': 'POSITIVE', 'score': 0.5612}]

# Batch: 10,000 reviews processed in 23 seconds (GPU)
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Multilingual** | `"Use nlptown/bert-base-multilingual-uncased-sentiment"` |
| **Aspect-based** | `"Extract aspect-level sentiments (food, service, ambiance)"` |
| **5-star scale** | `"Map sentiment to 1-5 star rating"` |

## 🔗 Related: [Text Classification BERT](text-classification-bert.md) · [Text Mining](../data-science/text-mining-wordcloud.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
