# Recipe: Medical Image Analysis (X-ray)

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Tags:** `medical`, `dicom`, `x-ray`, `classification`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — medical imaging CNNs with large DICOM files need GPU + RAM

## 🎯 Goal
Analyze **medical images** (X-rays, CT scans) — classify pathologies, segment regions of interest, and generate diagnostic reports.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a medical image analysis notebook.
**Dataset:** [ChestX-ray14 | NIH sample | DICOM files from Drive]
1. Setup: Install pydicom, torch, torchvision. Load pretrained DenseNet-121.
2. DICOM Loading: Read DICOM files, extract metadata, display with windowing
3. Preprocessing: Resize, normalize, augment for medical imaging
4. Classification: Detect pathologies (pneumonia, cardiomegaly, etc.)
5. Grad-CAM: Highlight regions the model focuses on (explainability!)
6. Metrics: AUC-ROC per pathology, sensitivity, specificity
7. Report: Generate structured radiology report from predictions
```

## 💻 Key Output
```python
# Predictions for chest_xray_001.dcm:
# Pneumonia: 0.87 (HIGH) | Cardiomegaly: 0.23 (LOW) | Normal: 0.12
# Grad-CAM highlights lower-right lung region (consistent with pneumonia)
```

## ⚠️ Disclaimer
> This is for educational/research purposes only. Not for clinical diagnosis.

## 🔗 Related: [Image Classifier CNN](../gpu-computing/image-classifier-cnn.md) · [Satellite Image Classification](satellite-classification.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
