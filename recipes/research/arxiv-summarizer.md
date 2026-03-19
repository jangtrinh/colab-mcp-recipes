# Recipe: ArXiv Paper Summarizer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `arxiv`, `summarization`, `research`, `llm`
> **Colab Advantage:** 🆓 GPU for LLM summarization + arxiv API pre-accessible

## 🎯 Goal
Automatically **summarize arXiv papers** — fetch papers by topic, extract key findings, generate structured summaries, and create reading lists.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create an ArXiv summarizer notebook.
1. Search: Find papers by keyword/topic/author from arXiv API
2. Parse: Extract title, abstract, authors, date, PDF link
3. Summarize: Generate structured summary (Problem, Method, Results, Impact)
4. Compare: Side-by-side comparison of related papers
5. Reading List: Curate top 10 papers with priority ranking
6. Export: Summary report as markdown/PDF
```

## 💻 Key Output
```python
import arxiv
search = arxiv.Search(query="retrieval augmented generation", max_results=20)
# Fetched 20 papers | Summarized top 10 with Llama 3
# Paper: "RAG-Fusion: A New Approach..."
# Summary: Problem: retrieval quality. Method: reciprocal rank fusion.
#          Results: +12% on NQ benchmark. Impact: applicable to production RAG.
```

## 🔗 Related: [Literature Review](literature-review.md) · [Text Summarization](../generative-ai/text-summarization.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
