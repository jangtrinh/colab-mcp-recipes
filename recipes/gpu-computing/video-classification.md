# Recipe: Video Classification

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** Video AI
> **Tags:** `video`, `classification`, `3dcnn`, `timesformer`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — video models process hundreds of frames, impossible on CPU

## 🎯 Goal

Classify **video content** — action recognition, scene detection, or content moderation — using pretrained video transformers on Colab's GPU.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a video classification notebook.

**Dataset:** [Kinetics sample | UCF101 | custom videos from Drive]

1. Setup: Install pytorchvideo, transformers. Verify GPU.
2. Quick Demo: Classify 3 sample videos using pretrained VideoMAE
   - Show: predicted action, confidence, top-5 predictions
   - Display key frames with predictions overlaid
3. Batch Processing: Classify all videos in a Drive folder
   - Extract uniform frames (16 per video)
   - Run inference, store results in DataFrame
4. Analysis:
   - Action distribution chart
   - Confidence score histogram
   - Timeline visualization for long videos (scene changes)
5. Custom Training: Fine-tune on custom video categories
   - Data loading pipeline for video datasets
   - Training with gradient accumulation (memory efficiency)
6. Export: Save classification results as CSV + JSON
```

## 💻 Key Output

```python
from transformers import VideoMAEForVideoClassification, AutoProcessor
model = VideoMAEForVideoClassification.from_pretrained("MCG-NJU/videomae-base-finetuned-kinetics")
# Prediction: "playing basketball" (confidence: 0.94)
# Top-5: basketball (0.94), dunking (0.03), volleyball (0.01)...
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **YouTube** | `"Download and classify YouTube videos via yt-dlp"` |
| **Temporal** | `"Detect scene transitions and classify each scene"` |
| **NSFW filter** | `"Use for content moderation / NSFW detection"` |

## 🔗 Related: [Object Detection YOLO](object-detection-yolo.md) · [Image Classifier CNN](image-classifier-cnn.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
