# Recipe: Satellite Image Classification

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Tags:** `remote-sensing`, `satellite`, `geo`, `classification`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — satellite imagery (large tiles, many bands) needs GPU for training

## 🎯 Goal
Classify **satellite/aerial imagery** — land use classification, change detection, and environmental monitoring from space.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a satellite image classification notebook.
**Dataset:** [EuroSAT | UC Merced | custom GeoTIFF from Drive]
1. Setup: Install rasterio, torchgeo. Load EuroSAT dataset.
2. Explore: Visualize satellite bands (RGB, NIR, NDVI)
3. Train: Fine-tune ResNet-50 for 10 land-use classes
4. Evaluate: Confusion matrix, per-class accuracy, F1
5. Prediction Map: Classify large satellite tile with sliding window
6. Change Detection: Compare two time periods, highlight changes
7. Export: GeoTIFF prediction map + classification report
```

## 💻 Key Output
```python
# Classes: AnnualCrop, Forest, HerbaceousVeg, Highway, Industrial,
#          Pasture, PermanentCrop, Residential, River, SeaLake
# Best accuracy: 96.2% (ResNet-50, 20 epochs, T4 GPU)
# Prediction: 5000x5000 tile classified in 8.3s
```

## 🔗 Related: [Image Classifier CNN](../gpu-computing/image-classifier-cnn.md) · [Geographic Visualization](../data-science/geographic-visualization.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
