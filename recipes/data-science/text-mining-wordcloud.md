# Recipe: Text Mining & Word Cloud

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `nlp`, `wordcloud`, `tfidf`, `topic-modeling`
> **Colab Advantage:** 📦 Pre-installed sklearn provides TF-IDF out of the box

## 🎯 Goal
Extract **insights from text data** — keyword extraction, topic modeling, word clouds, and sentiment patterns from surveys, reviews, or articles.

## 📝 Prompt Template
```
Using Colab MCP, create a text mining notebook.
**Data:** [CSV_URL with text column or "sample product reviews"]
1. Preprocessing: Tokenize, remove stopwords, lemmatize
2. Word Frequency: Top 50 words, bigrams, trigrams
3. Word Cloud: Shaped word clouds with custom masks
4. TF-IDF: Extract most distinctive terms per category/group
5. Topic Modeling: LDA with 5-10 topics, show top words per topic
6. Sentiment Patterns: Word associations by sentiment
7. Export: Keyword CSV + word cloud images
```

## 💻 Key Output
```python
from wordcloud import WordCloud
from sklearn.feature_extraction.text import TfidfVectorizer
vectorizer = TfidfVectorizer(max_features=100, stop_words='english')
tfidf = vectorizer.fit_transform(texts)
# Top terms: "customer service" (0.42), "fast delivery" (0.38), "quality" (0.35)
# 5 topics discovered: Support, Shipping, Quality, Pricing, Returns
```

## 🔗 Related: [Sentiment Analysis](../gpu-computing/sentiment-analysis.md) · [NER](../gpu-computing/named-entity-recognition.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
