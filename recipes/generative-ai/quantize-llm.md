# Recipe: Quantize LLM to 4-bit (GPTQ/AWQ)

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** LLMs
> **Tags:** `quantization`, `gptq`, `awq`, `optimization`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — quantization calibration requires full model in VRAM

## 🎯 Goal

**Quantize** a large language model from 16-bit to 4-bit — reduce model size by 75% while maintaining quality, enabling deployment on consumer hardware.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a model quantization notebook.

**Model:** [MODEL_NAME, e.g. "meta-llama/Llama-3-8B"]
**Method:** [GPTQ | AWQ | bitsandbytes]

1. Setup: Install auto-gptq or autoawq. Load full-precision model.
2. Quantize: Run calibration with 128 samples from wikitext
3. Compare: Benchmark original vs quantized
   - Perplexity, MMLU accuracy, generation quality
   - Model size (GB), VRAM usage, tokens/sec
4. Export: Save quantized model in multiple formats
   - SafeTensors, GGUF (for llama.cpp)
5. Push: Upload to HuggingFace Hub
6. Test: Run inference on quantized model
```

## 💻 Key Output

```python
# Original: 16.0 GB, 7.2 tok/s on T4
# GPTQ 4-bit: 4.1 GB, 28.4 tok/s on T4 (3.9x faster!)
# Perplexity: 5.68 → 5.82 (+2.5% — acceptable)
```

## 🔗 Related: [Run Llama](run-llama.md) · [LoRA Merge](lora-merge-serve.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
