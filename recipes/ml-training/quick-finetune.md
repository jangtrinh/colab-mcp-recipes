# Recipe: Quick Fine-tune

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** ML Training
> **Tags:** `fine-tuning`, `huggingface`, `transformers`, `gpu`, `lora`

## 🎯 Goal

Fine-tune a pre-trained HuggingFace model on your custom dataset using Colab's **free T4 GPU** — with LoRA for memory efficiency, automatic evaluation, and model export.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A dataset — either:
  - A HuggingFace dataset name (e.g., `"imdb"`, `"ag_news"`)
  - A CSV with `text` and `label` columns
- A base model (e.g., `"distilbert-base-uncased"`, `"google/flan-t5-small"`)

## 📝 Prompt Template

```
Using Colab MCP, create a fine-tuning notebook with GPU runtime.

**Base Model:** [MODEL_NAME, e.g. "distilbert-base-uncased"]
**Dataset:** [DATASET_NAME or CSV_URL]
**Task:** [classification | summarization | question-answering]

1. **Environment Setup**
   - Enable GPU runtime
   - Install transformers, datasets, peft, accelerate, evaluate
   - Verify GPU availability (print device name and memory)

2. **Data Preparation**
   - Load dataset (split: 80% train, 10% val, 10% test)
   - Tokenize with model's tokenizer (max_length=512)
   - Show class distribution and sample examples

3. **Model Setup with LoRA**
   - Load base model
   - Apply LoRA adapter (r=16, alpha=32, dropout=0.1)
   - Print trainable params count vs total (should be <5%)

4. **Training**
   - TrainingArguments: 3 epochs, batch_size=16, lr=2e-5, warmup_ratio=0.1
   - Use fp16 for speed
   - Log metrics every 100 steps
   - Save best checkpoint by eval loss

5. **Evaluation**
   - Accuracy, F1, precision, recall on test set
   - Confusion matrix visualization
   - Show 5 correct and 5 incorrect predictions with confidence scores

6. **Export**
   - Merge LoRA weights back into base model
   - Save to Google Drive
   - Show how to load for inference
```

## 🔄 What the Agent Does

1. **Creates notebook** and switches to GPU runtime
2. **Installs ML stack** — transformers, peft, datasets, accelerate
3. **Loads and tokenizes** the dataset with proper splits
4. **Configures LoRA** — drastically reduces GPU memory usage
5. **Trains for 3 epochs** — logs loss/accuracy every 100 steps
6. **Evaluates on test set** — generates metrics + confusion matrix
7. **Saves fine-tuned model** to Google Drive for later use

## 💻 Example Output

### Cell 1: GPU Check

```python
!pip install -q transformers datasets peft accelerate evaluate scikit-learn

import torch
print(f"GPU: {torch.cuda.get_device_name(0)}")
print(f"Memory: {torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB")
print(f"CUDA: {torch.version.cuda}")
```

**Output:**
```
GPU: Tesla T4
Memory: 15.8 GB
CUDA: 12.1
```

### Cell 2: LoRA Setup

```python
from peft import LoraConfig, get_peft_model, TaskType

lora_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=16,
    lora_alpha=32,
    lora_dropout=0.1,
    target_modules=["q_lin", "v_lin"]  # DistilBERT attention layers
)

model = get_peft_model(model, lora_config)

# Parameter efficiency report
trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
total = sum(p.numel() for p in model.parameters())
print(f"Trainable: {trainable:,} / {total:,} ({100 * trainable / total:.2f}%)")
```

**Output:**
```
Trainable: 592,130 / 67,547,394 (0.88%)
```

### Cell 3: Training Metrics

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    per_device_eval_batch_size=32,
    learning_rate=2e-5,
    warmup_ratio=0.1,
    fp16=True,
    eval_strategy="steps",
    eval_steps=100,
    logging_steps=100,
    save_strategy="steps",
    save_steps=100,
    load_best_model_at_end=True,
    metric_for_best_model="eval_loss",
    report_to="none",
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized["train"],
    eval_dataset=tokenized["validation"],
    compute_metrics=compute_metrics,
)

trainer.train()
```

**Output:**
```
Step 100: loss=0.432, eval_loss=0.298, eval_accuracy=0.891
Step 200: loss=0.251, eval_loss=0.247, eval_accuracy=0.912
Step 300: loss=0.189, eval_loss=0.234, eval_accuracy=0.921
...
Training completed in 8m 42s
```

### Cell 4: Test Results

```python
results = trainer.evaluate(tokenized["test"])
print(f"Test Accuracy: {results['eval_accuracy']:.4f}")
print(f"Test F1:       {results['eval_f1']:.4f}")
print(f"Test Loss:     {results['eval_loss']:.4f}")
```

**Output:**
```
Test Accuracy: 0.9187
Test F1:       0.9192
Test Loss:     0.2401
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Larger model** | `"Use 'microsoft/deberta-v3-base' instead"` |
| **QLoRA (4-bit)** | `"Use QLoRA with 4-bit quantization to fit larger models"` |
| **Multi-label** | `"This is multi-label classification, use BCEWithLogitsLoss"` |
| **Text generation** | `"Fine-tune for text generation using causal LM objective"` |
| **WandB logging** | `"Log to Weights & Biases, project name: [name]"` |

## 🔗 Related Recipes

- [Hyperparameter Sweep](hyperparameter-sweep.md) — find optimal training config
- [Model Comparison](model-comparison.md) — try multiple architectures
- [Experiment Journal](../research/experiment-journal.md) — track your experiments

---

← [Back to Catalog](../../README.md#-recipe-catalog)
