# Recipe: Image Super-Resolution (Real-ESRGAN)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `super-res`, `upscaling`, `real-esrgan`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — 4x upscaling of high-res images requires GPU

## 🎯 Goal
**Upscale images** 2x-4x with AI — enhance old photos, low-res screenshots, and artwork using Real-ESRGAN.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create an image upscaling notebook.
1. Setup: Install realesrgan. Load RealESRGAN_x4plus model on GPU.
2. Upscale: Process 5 sample images (show before/after side-by-side)
3. Models: Compare x2, x4, anime-specific models
4. Batch: Upscale entire Drive folder, maintain directory structure
5. Quality: PSNR/SSIM metrics if ground truth available
6. Export: Save upscaled images to Drive (PNG for quality)
```

## 💻 Key Output
```python
from realesrgan import RealESRGANer
upsampler = RealESRGANer(scale=4, model_path='RealESRGAN_x4plus.pth', device='cuda')
output, _ = upsampler.enhance(img, outscale=4)
# 256x256 → 1024x1024 in 0.3s | 1080p → 4K in 2.1s
```

## 🔗 Related: [Background Removal](background-removal.md) · [Stable Diffusion](../generative-ai/stable-diffusion.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
