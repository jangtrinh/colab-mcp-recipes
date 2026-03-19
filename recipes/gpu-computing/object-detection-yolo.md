# Recipe: Object Detection with YOLOv8

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Computer Vision
> **Tags:** `yolo`, `object-detection`, `ultralytics`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — YOLO inference and training runs 10-50x faster on T4

## 🎯 Goal

Run **YOLOv8 object detection** — detect objects in images/videos, train on custom datasets, and export optimized models — all on Colab's GPU.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a YOLOv8 object detection notebook.

**Task:** [detect | segment | classify | pose]
**Dataset:** [DATASET or "use COCO sample for demo"]

1. Setup: Install ultralytics, verify GPU
2. Quick Demo: Run pretrained YOLOv8n on 5 sample images, display results
3. Custom Training (if dataset provided):
   - Prepare dataset in YOLO format (images/ + labels/)
   - Train YOLOv8s for 50 epochs
   - Show training curves (mAP, loss)
4. Evaluate: mAP@50, mAP@50-95, per-class AP
   - Show detection results on 10 test images
   - Confusion matrix
5. Export: Save model as ONNX and TorchScript
   - Show inference code for deployment
   - Benchmark: FPS on GPU vs CPU

Display all images inline with bounding boxes and confidence scores.
```

## 💻 Key Output

```python
from ultralytics import YOLO

model = YOLO('yolov8s.pt')
results = model.predict('test_image.jpg', conf=0.5)
# Detected: 3 persons (0.95), 2 cars (0.89), 1 dog (0.82)

# Training results
# mAP@50: 0.847 | mAP@50-95: 0.623 | Precision: 0.891 | Recall: 0.812
# GPU inference: 142 FPS (T4) | CPU inference: 8 FPS
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Video detection** | `"Run detection on a YouTube video URL"` |
| **Instance segmentation** | `"Use YOLOv8s-seg for pixel-level masks"` |
| **Pose estimation** | `"Use YOLOv8s-pose for body keypoints"` |
| **Roboflow dataset** | `"Import dataset from Roboflow project [URL]"` |
| **Real-time webcam** | `"Set up webcam capture for live detection"` |

## 🔗 Related Recipes

- [Image Segmentation (SAM)](#) — segment-anything approach
- [Image Classifier CNN](#) — classification instead of detection

---

← [Back to Catalog](../../README.md#-recipe-catalog)
