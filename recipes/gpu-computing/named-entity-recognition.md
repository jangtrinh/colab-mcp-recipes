# Recipe: Named Entity Recognition (NER)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** NLP
> **Tags:** `ner`, `spacy`, `transformers`, `entity-extraction`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — transformer-based NER models need GPU for practical speed

## 🎯 Goal

Extract **named entities** (people, organizations, locations, dates, monetary values) from any text — with visualization, custom entity support, and batch processing.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a NER extraction notebook.

**Data:** [TEXT_URL, CSV, or "sample news articles"]

1. Setup: Install spacy, transformers. Download en_core_web_trf model
2. Quick Demo: Extract entities from 3 sample paragraphs
   - Display with spacy.displacy (color-coded entities)
3. Batch Processing: Run NER on entire dataset
   - Extract: PERSON, ORG, GPE, DATE, MONEY, PRODUCT
   - Store results in structured DataFrame
4. Analysis:
   - Most frequent entities per type (bar charts)
   - Entity co-occurrence network graph
   - Entity timeline (if dates present)
5. Custom NER (optional): Fine-tune for domain-specific entities
   - Medical terms, product names, etc.
6. Export: Entity-annotated CSV + JSON
```

## 💻 Key Output

```python
import spacy
nlp = spacy.load("en_core_web_trf")
doc = nlp("Apple CEO Tim Cook announced a $3B investment in Austin, Texas on March 15.")
# Entities: Apple (ORG), Tim Cook (PERSON), $3B (MONEY), Austin, Texas (GPE), March 15 (DATE)
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Medical NER** | `"Use en_core_sci_lg for biomedical entities"` |
| **Multilingual** | `"Use xx_ent_wiki_sm for multilingual NER"` |
| **Relation extraction** | `"Also extract relationships between entities"` |

## 🔗 Related: [Text Classification BERT](text-classification-bert.md) · [Sentiment Analysis](sentiment-analysis.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
