# Recipe: Batch Image Processor (Drive)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `drive`, `images`, `batch`, `pillow`
> **Colab Advantage:** 🔗 Drive mount + GPU for accelerated image processing

## 🎯 Goal
**Batch process** images from Google Drive — resize, compress, watermark, format convert, and thumbnail generation at scale.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a batch image processor notebook.
1. Mount Drive, scan image folder (JPG, PNG, WEBP, HEIC)
2. Resize: Generate web-optimized versions (1200px max width)
3. Thumbnails: Create 200x200 thumbnails for catalog
4. Compress: Reduce file size while maintaining quality (target <500KB)
5. Watermark: Add text or logo watermark to all images
6. Convert: HEIC → JPG, PNG → WEBP for web
7. Metadata: Extract and report EXIF data (camera, date, GPS)
8. Export: Processed images to new Drive folder, summary CSV
```

## 💻 Key Output
```python
from PIL import Image
import os
# Processed 450 images from /MyDrive/Photos/
# Resized: 450 | Thumbnails: 450 | Converted HEIC→JPG: 89
# Original size: 3.2 GB → Optimized: 780 MB (76% reduction)
```

## 🔗 Related: [Drive File Organizer](drive-file-organizer.md) · [Background Removal](../cv/background-removal.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
