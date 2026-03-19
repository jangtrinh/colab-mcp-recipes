# Recipe: ControlNet Guided Image Generation

> **Difficulty:** 🔴 Advanced · **Time:** ~15 min · **Category:** Image Generation
> **Tags:** `controlnet`, `diffusion`, `edge-detection`, `depth`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — ControlNet + SD requires 10+ GB VRAM

## 🎯 Goal

Generate images with **precise structural control** — use edge maps, depth maps, pose skeletons, or scribbles to guide Stable Diffusion output.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a ControlNet image generation notebook.

1. Setup: Install diffusers, controlnet-aux. Verify GPU.
2. Canny Edge Control: Generate image guided by edge-detected photo
3. Depth Map Control: Generate scene from depth estimation
4. Pose Control: Generate character from pose skeleton
5. Scribble Control: Generate from hand-drawn sketch
6. Compare: Same prompt with/without ControlNet (side-by-side grid)
7. Parameters: Conditioning scale effects (0.3, 0.7, 1.0)
8. Export: Save all results with control images to Drive
```

## 💻 Key Output

```python
from diffusers import ControlNetModel, StableDiffusionControlNetPipeline
controlnet = ControlNetModel.from_pretrained("lllyasviel/sd-controlnet-canny")
pipe = StableDiffusionControlNetPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5", controlnet=controlnet).to("cuda")
image = pipe("futuristic cityscape", image=canny_image, num_inference_steps=30).images[0]
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Multi-ControlNet** | `"Combine Canny + Depth for maximum control"` |
| **QR Code art** | `"Generate artistic QR code using ControlNet"` |
| **Architecture** | `"Generate building designs from floor plan sketches"` |

## 🔗 Related: [Stable Diffusion](stable-diffusion.md) · [Image Inpainting](image-inpainting.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
