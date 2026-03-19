# Recipe: LoRA Adapter Merging & Serving

> **Difficulty:** 🔴 Advanced · **Time:** ~10 min · **Category:** LLMs
> **Tags:** `lora`, `merge`, `peft`, `serving`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — merging and testing requires full model in memory

## 🎯 Goal

**Merge LoRA adapters** into base models and serve them — combine multiple fine-tuned skills into one model, push to HuggingFace Hub.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a LoRA merging notebook.

1. Setup: Install peft, transformers. Load base model + LoRA adapter.
2. Merge: Combine LoRA weights into base model
3. Compare: Inference before vs after merge (verify no quality loss)
4. Multi-LoRA: Merge multiple adapters (ties, DARE, linear)
5. Quantize: Convert merged model to GGUF for local deployment
6. Push: Upload merged model to HuggingFace Hub
7. Serve: FastAPI + ngrok for API access
```

## 💻 Key Output

```python
from peft import PeftModel
model = AutoModelForCausalLM.from_pretrained("base-model")
model = PeftModel.from_pretrained(model, "my-lora-adapter")
merged = model.merge_and_unload()
# Base: 7B params | LoRA: 4M params (0.06%) | Merged: 7B params
# Quality check: MMLU before=62.3, after=62.1 (within tolerance ✅)
```

## 🔗 Related: [Quick Fine-tune](../ml-training/quick-finetune.md) · [Quantize LLM](quantize-llm.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
