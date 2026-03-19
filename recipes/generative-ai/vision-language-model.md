# Recipe: Multi-modal Vision+Language (VLM)

> **Difficulty:** 🔴 Advanced · **Time:** ~15 min · **Category:** LLMs
> **Tags:** `vlm`, `vision-language`, `multimodal`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — VLMs need 8-16 GB VRAM for inference

## 🎯 Goal

Run **Vision-Language Models** that understand both images and text — describe images, answer visual questions, extract information from screenshots.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a VLM notebook.

**Model:** [llava-hf/llava-v1.6-mistral-7b-hf | Qwen/Qwen2-VL-7B]

1. Setup: Load VLM in 4-bit on GPU
2. Demos: Process 5 diverse images
   - Image description, Visual Q&A, Object counting
   - Chart/graph interpretation, Document understanding
3. Practical Use Cases:
   - Receipt/invoice data extraction → structured JSON
   - Screenshot UI analysis → accessibility report
   - Diagram → code conversion
4. Batch: Process folder of images with same question
5. Benchmark: Speed and quality across models
```

## 💻 Key Output

```python
# Image: a restaurant receipt
# Query: "Extract all items and totals as JSON"
# Output: {"items": [{"name": "Pizza", "price": 15.99}, ...], "total": 42.50}
```

## 🔗 Related: [Run Llama](run-llama.md) · [OCR Pipeline](../cv/ocr-pipeline.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
