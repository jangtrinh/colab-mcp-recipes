# Recipe: Run Llama 3 on Colab

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** LLMs
> **Tags:** `llama`, `ollama`, `llm`, `inference`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — run 7B-13B parameter LLMs that need 8-16GB VRAM

## 🎯 Goal

Run **Llama 3** (or any open-source LLM) on Colab's free GPU — with chat interface, system prompts, and API server for downstream use.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create an LLM inference notebook.

**Model:** [meta-llama/Llama-3-8B-Instruct | other HF model]

1. Setup: Install transformers, accelerate, bitsandbytes. Verify GPU.
2. Load Model: Load in 4-bit quantization (bnb) to fit T4
   - Print: model size, VRAM usage, quantization config
3. Chat Demo: Interactive chat loop
   - System prompt support
   - Conversation history management
   - Temperature and top-p controls
4. Use Cases: Demo 5 practical applications
   - Summarization, Code generation, Translation
   - Question answering, Creative writing
5. Benchmark: Token generation speed (tokens/sec)
6. API Mode: Serve via FastAPI + ngrok for external access
   - POST /chat endpoint
   - Streaming response support
```

## 💻 Key Output

```python
from transformers import AutoTokenizer, AutoModelForCausalLM, BitsAndBytesConfig
import torch

bnb = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_compute_dtype=torch.float16)
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3-8B-Instruct",
    quantization_config=bnb, device_map="auto")
# VRAM: 5.2 GB (4-bit) | Speed: 42 tokens/sec on T4

response = chat("Explain quantum computing in 3 sentences")
# → "Quantum computing leverages quantum mechanical phenomena..."
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Mistral** | `"Use mistralai/Mistral-7B-Instruct-v0.3"` |
| **Phi-3** | `"Use microsoft/Phi-3-mini-4k-instruct (smaller, faster)"` |
| **Ollama** | `"Install Ollama for easier model management"` |
| **GGUF** | `"Use llama-cpp-python for GGUF format models"` |

## 🔗 Related: [RAG Pipeline](rag-pipeline.md) · [Chatbot with Memory](chatbot-with-memory.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
