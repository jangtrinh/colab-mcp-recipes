# Recipe: Image Inpainting & Outpainting

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Image Generation
> **Tags:** `inpainting`, `outpainting`, `diffusion`, `editing`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — diffusion inpainting requires 6+ GB VRAM

## 🎯 Goal

**Edit images** by painting over regions and replacing them with AI-generated content — remove objects, extend images, or change elements naturally.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create an inpainting/outpainting notebook.

1. Setup: Install diffusers. Load runwayml/stable-diffusion-inpainting.
2. Inpainting Demos:
   - Remove an object (create mask, fill with scenery)
   - Replace clothing/outfit on a person
   - Change background while keeping subject
3. Outpainting: Extend image canvas in any direction
   - Panoramic extension (2x wider)
   - Vertical extension (taller)
4. Mask Creation: Auto-generate masks using SAM
5. Compare: Original vs inpainted side-by-side
6. Batch: Process multiple images with same edit
7. Export: Save all results to Drive
```

## 💻 Key Output

```python
from diffusers import StableDiffusionInpaintPipeline
pipe = StableDiffusionInpaintPipeline.from_pretrained(
    "runwayml/stable-diffusion-inpainting").to("cuda")
result = pipe(prompt="beautiful garden", image=original, mask_image=mask).images[0]
# Object removed and replaced with garden scene
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Auto-mask** | `"Use SAM to auto-detect objects for masking"` |
| **Product photos** | `"Replace product backgrounds professionally"` |
| **Restoration** | `"Restore damaged/old photos"` |

## 🔗 Related: [Stable Diffusion](stable-diffusion.md) · [Background Removal](../cv/background-removal.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
