# Recipe: Face Generation with StyleGAN

> **Difficulty:** 🔴 Advanced · **Time:** ~15 min · **Category:** Generative AI
> **Tags:** `gan`, `stylegan`, `face-generation`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — StyleGAN2/3 requires 8+ GB VRAM

## 🎯 Goal

Generate **photorealistic faces** with StyleGAN — explore latent space, interpolate between faces, and edit facial attributes.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a StyleGAN face generation notebook.

1. Setup: Load pretrained StyleGAN2-ADA (FFHQ 1024x1024)
2. Generate: Create 16 random face images in a grid
3. Latent Exploration:
   - Interpolation between two faces (10-step morph)
   - Style mixing (combine hair from one, face from another)
4. Attribute Editing: Find and apply latent directions for
   - Age, gender, smile, glasses, hair color
5. Truncation Trick: Show quality vs diversity trade-off
6. Projection: Map a real face photo to latent space
7. Export: GIF of face morphing, attribute slider
```

## 💻 Key Output

```python
# Generated 16 faces at 1024x1024 in 2.1s on T4
# Interpolation: 10-step morph between face A and B
# Attribute edit: same face → younger, smiling, with glasses
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Art faces** | `"Use AFHQ model for animal face generation"` |
| **Custom training** | `"Train on custom face dataset (need 5K+ images)"` |
| **Video morph** | `"Create smooth 30fps morph video between faces"` |

## 🔗 Related: [Stable Diffusion](stable-diffusion.md) · [ControlNet](controlnet-image-gen.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
