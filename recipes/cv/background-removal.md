# Recipe: Background Removal (rembg)

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `background`, `rembg`, `segmentation`, `product-photos`
> **Colab Advantage:** 🆓 Free GPU — U2-Net model processes images 10x faster on GPU

## 🎯 Goal
**Remove backgrounds** from images automatically — perfect for product photography, profile pictures, and graphic design.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a background removal notebook.
1. Setup: Install rembg[gpu]. Verify GPU.
2. Demo: Remove backgrounds from 5 images (show before/after)
3. Options: White bg, transparent bg, custom bg, blur bg
4. Batch: Process entire Drive folder of product photos
5. Fine-tuning: Adjust alpha matte for hair/fur details
6. Export: Save PNG (transparent) + JPG (white bg) to Drive
```

## 💻 Key Output
```python
from rembg import remove
from PIL import Image
output = remove(Image.open("product.jpg"))  # Transparent background
output.save("product_nobg.png")
# Batch: 50 product photos processed in 12s on T4
```

## 🔗 Related: [Image Segmentation SAM](image-segmentation-sam.md) · [Image Inpainting](../generative-ai/image-inpainting.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
