# Recipe: Gemini API Playground

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `gemini`, `api`, `multimodal`, `google-ai`
> **Colab Advantage:** 🔗 Google auth makes Gemini API setup one-liner in Colab

## 🎯 Goal
Experiment with **Google Gemini API** — text generation, multimodal (image+text), code generation, and function calling — all from Colab.

## 📝 Prompt Template
```
Using Colab MCP, create a Gemini API playground notebook.
1. Setup: Install google-generativeai, configure API key
2. Text: Chat completion, summarization, translation
3. Multimodal: Send image + question → get answer
4. Code: Generate and explain code
5. Structured Output: JSON mode, function calling
6. Streaming: Real-time token streaming
7. Compare: Gemini Flash vs Pro (speed vs quality)
8. Cost: Token usage tracking
```

## 💻 Key Output
```python
import google.generativeai as genai
genai.configure(api_key="...")
model = genai.GenerativeModel("gemini-2.0-flash")
response = model.generate_content(["Describe this image", image])
# Multimodal: "The image shows a sunset over mountains with..."
# Gemini Flash: 0.3s latency, 2,847 tok/s
```

## 🔗 Related: [Vision-Language Model](../generative-ai/vision-language-model.md) · [Chatbot with Memory](../generative-ai/chatbot-with-memory.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
