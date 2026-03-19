# Recipe: RAG Pipeline (Retrieval-Augmented Generation)

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** LLMs
> **Tags:** `rag`, `embeddings`, `vector-search`, `langchain`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — embedding generation + LLM inference both need GPU

## 🎯 Goal

Build a **RAG pipeline** — upload your own documents, create embeddings, and chat with your data using a local LLM — no API cost, full privacy.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a RAG pipeline notebook.

**Documents:** [PDF_URL, "folder of PDFs on Drive", or "Wikipedia articles"]

1. Setup: Install langchain, chromadb, sentence-transformers, transformers
2. Document Ingestion:
   - Load PDFs/text files from source
   - Chunk with RecursiveCharacterTextSplitter (chunk_size=512, overlap=50)
   - Show: total documents, chunks, avg chunk size
3. Embedding: Generate embeddings (all-MiniLM-L6-v2) on GPU
   - Store in ChromaDB vector store
   - Embedding speed benchmark
4. Retrieval: Semantic search demo
   - Query → top-5 relevant chunks with similarity scores
   - Show source document and page numbers
5. Generation: Load LLM (Llama 3 8B, 4-bit)
   - Chain: query → retrieve → prompt → generate
   - Compare: with RAG vs without RAG (hallucination check)
6. Evaluate: RAG quality metrics
   - Answer relevancy, faithfulness, context precision
7. Chat Interface: Multi-turn Q&A with conversation history
```

## 💻 Key Output

```python
# Ingested: 15 PDFs → 2,847 chunks → 2,847 embeddings (18s on T4)
# Query: "What are the main findings of the 2024 report?"
# Retrieved: 5 chunks from report_2024.pdf (pages 12, 15, 23)
# Answer: "The main findings include... [backed by 3 sources]"
# Hallucination check: All claims traceable to source ✅
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **API-based** | `"Use Google Gemini API instead of local LLM"` |
| **Multi-modal** | `"Support images and tables from documents"` |
| **Hybrid search** | `"Combine semantic + keyword (BM25) search"` |
| **Chat memory** | `"Add ConversationBufferMemory for follow-ups"` |

## 🔗 Related: [Run Llama](run-llama.md) · [Embedding Generator](embedding-generator.md) · [Chatbot with Memory](chatbot-with-memory.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
