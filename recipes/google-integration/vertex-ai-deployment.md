# Recipe: Vertex AI Model Deployment

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Tags:** `vertex`, `deployment`, `serving`, `api`
> **Colab Advantage:** 🔗 Google Cloud auth + GPU for model prep before deploying to Vertex

## 🎯 Goal
Deploy a trained model to **Vertex AI** for production serving — from Colab training to a live API endpoint.

## 📝 Prompt Template
```
Using Colab MCP with GPU, deploy a model to Vertex AI.
1. Auth: Configure Google Cloud project and Vertex AI SDK
2. Prepare: Serialize model (TorchScript/SavedModel/ONNX)
3. Upload: Push model artifact to GCS bucket
4. Deploy: Create Vertex AI endpoint, deploy model
5. Test: Send prediction request to endpoint
6. Monitor: Set up prediction logging
7. Cleanup: Instructions for teardown to avoid costs
```

## 💻 Key Output
```python
from google.cloud import aiplatform
aiplatform.init(project="my-project", location="us-central1")
model = aiplatform.Model.upload(display_name="my-model",
    artifact_uri="gs://bucket/model/", serving_container_image_uri=container)
endpoint = model.deploy(machine_type="n1-standard-4")
# Endpoint live: https://us-central1-aiplatform.googleapis.com/v1/projects/...
# Latency: 45ms p50, 120ms p99
```

## 🔗 Related: [Quick Fine-tune](../ml-training/quick-finetune.md) · [Gemini API](gemini-api-playground.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
