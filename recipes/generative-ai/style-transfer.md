# Recipe: Neural Style Transfer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Image Generation
> **Tags:** `style-transfer`, `cnn`, `artistic`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — iterative optimization needs GPU for practical speed

## 🎯 Goal

Apply the **artistic style** of one image (Van Gogh, Monet, etc.) to another — create stunning artistic transformations using neural style transfer.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a style transfer notebook.

1. Setup: Install torch, torchvision. Load VGG-19 features.
2. Fast Demo: Use pretrained fast style transfer on 5 images
3. Custom: Optimization-based transfer (Gatys et al.)
   - Content image + Style image → Styled result
   - Show progress every 100 iterations
   - Adjustable content/style weight ratio
4. Gallery: Apply 5 famous art styles to one photo
5. Video: Apply style to video frame-by-frame (temporal consistency)
6. Export: High-res output saved to Drive
```

## 💻 Key Output

```python
# Optimization-based: 500 iterations in 45s on T4
# Content: photo.jpg | Style: starry_night.jpg
# Result: Photo rendered in Van Gogh's brushstroke style
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Real-time** | `"Use Johnson fast style transfer for instant results"` |
| **Multiple styles** | `"Blend two styles (50% Picasso + 50% Monet)"` |
| **Video** | `"Apply with temporal smoothing for video consistency"` |

## 🔗 Related: [Stable Diffusion](stable-diffusion.md) · [Image Super-Resolution](../cv/image-super-resolution.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
