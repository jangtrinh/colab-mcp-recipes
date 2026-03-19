# Recipe: Image Classifier from Scratch (CNN)

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** Deep Learning
> **Tags:** `pytorch`, `cnn`, `image-classification`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — train CNNs that would take hours on CPU in minutes on T4

## 🎯 Goal

Build and train a **Convolutional Neural Network from scratch** on any image dataset — with data augmentation, training curves, and a confusion matrix — all on Colab's free GPU.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create an image classification notebook.

**Dataset:** [DATASET, e.g. "CIFAR-10" or "a folder of cat/dog images on Drive"]
**Number of classes:** [N]

1. Setup: Enable GPU, install torchvision, verify CUDA
2. Data: Load dataset with train/val/test splits (70/15/15)
   - Apply augmentation: RandomHorizontalFlip, RandomRotation, ColorJitter
   - Show 16 sample images in a grid with labels
   - Print class distribution
3. Model: Build a CNN with:
   - 3 conv blocks (Conv2d → BatchNorm → ReLU → MaxPool)
   - 2 fully connected layers with dropout
   - Print model summary with parameter count
4. Train: 25 epochs, Adam optimizer, lr=0.001, CrossEntropyLoss
   - Learning rate scheduler (ReduceLROnPlateau)
   - Track train/val loss and accuracy per epoch
   - Save best model checkpoint
5. Evaluate:
   - Test accuracy, precision, recall, F1 (per class)
   - Confusion matrix heatmap
   - Show 10 correct and 10 wrong predictions with confidence
6. Export: Save model to Google Drive, show inference code snippet

Use matplotlib for all plots with figsize=(12, 6).
```

## 💻 Key Output

```python
# Model architecture
CNN(
  (features): Sequential(
    Conv2d(3, 32) → BatchNorm → ReLU → MaxPool
    Conv2d(32, 64) → BatchNorm → ReLU → MaxPool
    Conv2d(64, 128) → BatchNorm → ReLU → MaxPool
  )
  (classifier): Sequential(FC(128*4*4, 256) → Dropout(0.5) → FC(256, 10))
)
Total params: 1,234,570 | Trainable: 1,234,570

# Training output
Epoch 25/25 — Train Loss: 0.312, Train Acc: 89.2% | Val Loss: 0.391, Val Acc: 86.7%
Best model saved at epoch 22 (Val Acc: 87.1%)
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Transfer learning** | `"Use pretrained ResNet-18 instead of building from scratch"` |
| **Custom dataset** | `"Load images from Google Drive folder /MyDrive/dataset/"` |
| **Grad-CAM** | `"Add Grad-CAM visualization to show what the model sees"` |
| **TensorBoard** | `"Add TensorBoard logging for interactive training curves"` |

## 🔗 Related Recipes

- [Model Comparison](../ml-training/model-comparison.md) — compare CNN vs pretrained
- [Quick Fine-tune](../ml-training/quick-finetune.md) — fine-tune instead of training from scratch

---

← [Back to Catalog](../../README.md#-recipe-catalog)
