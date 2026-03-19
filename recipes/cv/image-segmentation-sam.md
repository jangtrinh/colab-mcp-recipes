# Recipe: Image Segmentation (SAM)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Computer Vision
> **Tags:** `sam`, `segmentation`, `segment-anything`, `meta`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — SAM ViT-H needs 7+ GB VRAM

## 🎯 Goal

**Segment anything** in images — use Meta's SAM to automatically detect and outline every object, or segment specific objects with point/box prompts.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a SAM segmentation notebook.

1. Setup: Install segment-anything. Download SAM ViT-H checkpoint.
2. Auto-Segment: Detect all objects in 5 images (show colored masks)
3. Prompted: Segment specific objects with point clicks or box prompts
4. Batch: Process folder of images, extract all object masks
5. Applications: Background removal, object counting, measurement
6. Export: Save individual object crops + masks to Drive
```

## 💻 Key Output

```python
from segment_anything import SamAutomaticMaskGenerator, sam_model_registry
sam = sam_model_registry["vit_h"](checkpoint="sam_vit_h.pth").to("cuda")
generator = SamAutomaticMaskGenerator(sam)
masks = generator.generate(image)
# Found 47 objects | Processing: 2.3s on T4
```

## 🔗 Related: [Object Detection YOLO](../gpu-computing/object-detection-yolo.md) · [Background Removal](background-removal.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
