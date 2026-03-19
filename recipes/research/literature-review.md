# Recipe: Literature Review

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Research
> **Tags:** `literature`, `survey`, `arxiv`, `semantic-scholar`, `bibliometrics`

## 🎯 Goal

Given a research topic, **automatically survey recent papers**, extract key information, generate a citation network, summary table, and trend analysis — producing a structured literature review notebook.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A research topic or set of keywords
- Optional: Semantic Scholar API key (free, higher rate limits)

## 📝 Prompt Template

```
Using Colab MCP, create an automated literature review notebook.

**Topic:** [YOUR_RESEARCH_TOPIC]
**Scope:** Last [N] years, top [M] papers
**Keywords:** [keyword1, keyword2, keyword3]

1. **Setup**
   - Install semanticscholar, arxiv, pandas, plotly, wordcloud
   - Configure API clients

2. **Paper Collection**
   - Search Semantic Scholar API for top papers matching keywords
   - Fetch: title, authors, year, citation count, abstract, venue
   - Collect at least 30 relevant papers
   - Sort by citation count (most influential first)

3. **Summary Table**
   - Table: Title, Authors, Year, Citations, Venue, Key Contribution
   - Highlight top 10 most-cited papers

4. **Trend Analysis**
   - Papers per year (bar chart)
   - Citation trends over time
   - Top venues/conferences (pie chart)
   - Top authors by paper count

5. **Topic Clustering**
   - Extract keywords from abstracts using TF-IDF
   - Word cloud of most frequent terms
   - Group papers into 3-5 sub-topics
   - Show which sub-topics are growing vs declining

6. **Reading List**
   - Priority-ranked list: "Must Read" (top 5), "Should Read" (next 10), "Optional" (rest)
   - Each with a 1-sentence summary of why

7. **Gaps & Opportunities**
   - Identify under-explored sub-topics
   - Suggest potential research directions

Format all outputs with clean markdown and charts.
```

## 🔄 What the Agent Does

1. **Creates notebook** titled "Literature Review: [topic]"
2. **Queries Semantic Scholar API** — fetches 30+ papers with metadata
3. **Builds structured DataFrame** — title, authors, citations, etc.
4. **Generates trend charts** — publication and citation patterns
5. **Runs TF-IDF clustering** on abstracts to find sub-topics
6. **Creates word cloud** from research keywords
7. **Writes prioritized reading list** and identifies research gaps

## 💻 Example Output

### Cell 1: Paper Collection

```python
from semanticscholar import SemanticScholar

sch = SemanticScholar()
results = sch.search_paper(
    "retrieval augmented generation",
    limit=50,
    fields=["title", "authors", "year", "citationCount",
            "abstract", "venue", "externalIds"]
)

papers = []
for paper in results:
    papers.append({
        'title': paper.title,
        'authors': ', '.join([a.name for a in paper.authors[:3]]),
        'year': paper.year,
        'citations': paper.citationCount,
        'venue': paper.venue or 'Preprint',
        'abstract': paper.abstract or '',
        'arxiv': paper.externalIds.get('ArXiv', '')
    })

df = pd.DataFrame(papers).sort_values('citations', ascending=False)
print(f"Collected {len(df)} papers on 'Retrieval Augmented Generation'")
print(f"Year range: {df['year'].min()} - {df['year'].max()}")
print(f"Total citations: {df['citations'].sum():,}")
```

### Cell 2: Must-Read List

```markdown
## 📖 Prioritized Reading List

### 🔴 Must Read (Top 5)
1. **"Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"**
   Lewis et al., 2020 — *NeurIPS* — 2,847 citations
   → The foundational RAG paper. Defines the retrieve-then-generate paradigm.

2. **"REALM: Retrieval-Augmented Language Model Pre-Training"**
   Guu et al., 2020 — *ICML* — 1,523 citations
   → Pre-training with retrieval. Shows retrieval can replace larger models.

3. ...
```

### Cell 3: Topic Growth

```python
fig = px.line(yearly_topics, x='year', y='count', color='cluster',
              title='Research Sub-Topic Growth Over Time',
              labels={'count': 'Papers', 'cluster': 'Sub-Topic'})
fig.update_layout(template='plotly_dark')
fig.show()
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Specific venue** | `"Only papers from NeurIPS, ICML, ACL"` |
| **Citation network** | `"Build a citation graph showing paper connections"` |
| **BibTeX export** | `"Generate a .bib file for all collected papers"` |
| **Compare surveys** | `"Compare findings with existing survey: [URL]"` |

## 🔗 Related Recipes

- [Paper Reproducer](paper-reproducer.md) — reproduce top papers from your review
- [Experiment Journal](experiment-journal.md) — track your own research
- [Tutorial Generator](../education/tutorial-generator.md) — create a tutorial from findings

---

← [Back to Catalog](../../README.md#-recipe-catalog)
