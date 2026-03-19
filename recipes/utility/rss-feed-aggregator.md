# Recipe: RSS Feed Aggregator

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `rss`, `feedparser`, `news`, `aggregation`
> **Colab Advantage:** ⚡ Zero-setup Python — no server needed for RSS processing

## 🎯 Goal
Aggregate **RSS/Atom feeds** — collect articles from multiple sources, extract content, generate summaries, and create digest reports.

## 📝 Prompt Template
```
Using Colab MCP, create an RSS aggregator notebook.
**Feeds:** [LIST_OF_RSS_URLS or "top tech news feeds"]
1. Parse: Fetch and parse 10+ RSS feeds with feedparser
2. Merge: Combine all entries, deduplicate, sort by date
3. Analysis: Publication frequency, top sources, trending topics
4. Summary: Auto-summarize top articles (using LLM if GPU available)
5. Export: Daily digest as HTML email, markdown, or Google Sheet
```

## 💻 Key Output
```python
import feedparser
feeds = ["https://hn.algolia.com/api/v1/rss", ...]
# Aggregated 247 articles from 12 feeds (last 24h)
# Top topics: AI (45), Python (23), Security (18)
# Digest exported as HTML email ✅
```

## 🔗 Related: [Scheduled Scraper](../automation/scheduled-scraper.md) · [Text Mining](../data-science/text-mining-wordcloud.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
