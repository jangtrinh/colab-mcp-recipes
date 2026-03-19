# Recipe: Stable Diffusion Image Generator

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Category:** Image Generation
> **Tags:** `stable-diffusion`, `diffusers`, `text-to-image`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — SD needs 6-10GB VRAM, perfect for Colab T4

## 🎯 Goal

Generate **images from text prompts** using Stable Diffusion — with prompt engineering tips, negative prompts, and batch generation.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a Stable Diffusion notebook.

**Model:** [stabilityai/stable-diffusion-xl-base-1.0 | runwayml/stable-diffusion-v1-5]

1. Setup: Install diffusers, transformers, accelerate. Verify GPU.
2. Generate: Create images from 5 different prompts
   - Show each image with the prompt used
   - Include negative prompts for quality
   - Use guidance_scale=7.5, steps=30
3. Prompt Engineering Guide:
   - Style modifiers (photorealistic, anime, watercolor, oil painting)
   - Quality boosters (8k, detailed, sharp focus, professional)
   - Negative prompts (blurry, low quality, distorted)
4. Variations: Generate 4 variations of the same prompt
   - Different seeds, show in 2x2 grid
5. Parameters: Demo the effect of:
   - Guidance scale (3, 7, 15)
   - Steps (10, 30, 50)
   - Image size (512x512, 768x768, 1024x1024)
6. Batch: Generate 20 images from a list of prompts
7. Export: Save all images to Google Drive with metadata JSON
```

## 💻 Key Output

```python
from diffusers import DiffusionPipeline
import torch

pipe = DiffusionPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0",
    torch_dtype=torch.float16).to("cuda")

image = pipe("A serene Japanese garden at sunset, cherry blossoms, koi pond, 8k",
    negative_prompt="blurry, low quality, distorted",
    num_inference_steps=30, guidance_scale=7.5).images[0]
# Generated 1024x1024 image in 8.2s on T4
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **SDXL Turbo** | `"Use SDXL Turbo for 1-step generation (instant)"` |
| **Img2Img** | `"Transform existing images with a style prompt"` |
| **LoRA styles** | `"Load a LoRA adaptor for anime/pixel art style"` |
| **IP-Adapter** | `"Use IP-Adapter for style reference from image"` |

## 🔗 Related: [ControlNet](controlnet-image-gen.md) · [Image Inpainting](image-inpainting.md) · [Style Transfer](style-transfer.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
