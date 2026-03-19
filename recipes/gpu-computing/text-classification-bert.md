# Recipe: Text Classification with BERT

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** NLP
> **Tags:** `bert`, `nlp`, `text-classification`, `transformers`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — BERT fine-tuning requires 8+ GB VRAM, perfect for T4

## 🎯 Goal

Fine-tune **BERT** for text classification — sentiment analysis, spam detection, topic categorization — with proper evaluation and inference pipeline.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a BERT text classification notebook.

**Dataset:** [DATASET, e.g. "imdb" or CSV with text/label columns]
**Task:** [sentiment | spam | topic | custom]
**Base Model:** [bert-base-uncased | distilbert-base-uncased]

1. Setup: Install transformers, datasets, evaluate. Verify GPU.
2. Data: Load and preprocess dataset
   - Tokenize with BERT tokenizer (max_length=256)
   - Show class distribution and sample texts
   - Train/val/test split (80/10/10)
3. Model: Load pretrained BERT + classification head
   - Print parameter count (total vs trainable)
   - Freeze/unfreeze strategy explanation
4. Train: 3 epochs, batch_size=16, lr=2e-5
   - fp16 mixed precision for speed
   - Evaluate every 500 steps
   - Save best checkpoint
5. Evaluate:
   - Accuracy, F1, precision, recall
   - Confusion matrix
   - Classification report per class
   - Show most confident correct & incorrect predictions
6. Inference: Create a predict() function for new texts
   - Demo with 5 custom examples
   - Show prediction confidence scores
```

## 💻 Key Output

```python
# Training
Epoch 3/3 — Loss: 0.189 | Val Accuracy: 93.2% | Val F1: 0.931

# Inference
predict("This movie was absolutely fantastic!")
# → Positive (confidence: 0.97)

predict("Terrible waste of time, boring plot")
# → Negative (confidence: 0.94)
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Multi-label** | `"Each text can have multiple labels"` |
| **Multilingual** | `"Use bert-base-multilingual-cased"` |
| **DistilBERT** | `"Use DistilBERT for 2x faster training"` |
| **Few-shot** | `"Only 100 labeled examples available, use SetFit"` |

## 🔗 Related Recipes

- [Sentiment Analysis Pipeline](#) — simpler pipeline approach
- [Quick Fine-tune](../ml-training/quick-finetune.md) — generic fine-tuning with LoRA
- [Named Entity Recognition](#) — token-level classification

---

← [Back to Catalog](../../README.md#-recipe-catalog)
