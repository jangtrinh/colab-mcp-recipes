# Recipe: Chatbot with Memory

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** LLMs
> **Tags:** `chatbot`, `langchain`, `memory`, `conversational`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — run conversational LLM with no API costs

## 🎯 Goal

Build a **chatbot with conversation memory** — maintains context across turns, supports system personas, and handles long conversations with summarization.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a chatbot with memory notebook.

1. Setup: Load Llama 3 8B (4-bit) on GPU
2. Memory Types: Implement and compare
   - Buffer Memory (stores all messages)
   - Window Memory (last N turns)
   - Summary Memory (LLM-summarized history)
3. System Personas: Demo 3 different characters
   - Helpful assistant, Python tutor, Creative writer
4. Chat Interface: Multi-turn conversation with clear formatting
5. Memory Inspection: Show what the bot remembers at each turn
6. Export: Save conversation as formatted markdown
```

## 💻 Key Output

```python
# Turn 1: User: "My name is Alex, I'm a data scientist"
# Turn 5: User: "What's my profession?"
# Bot: "You mentioned you're a data scientist, Alex!" ✅ (memory works)

# Memory buffer: [{"role": "user", "content": "My name is Alex..."}, ...]
```

## 🔗 Related: [Run Llama](run-llama.md) · [RAG Pipeline](rag-pipeline.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
