# Recipe: QR Code Generator (Batch)

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `qrcode`, `batch`, `images`
> **Colab Advantage:** ⚡ Zero-setup — generate hundreds of QR codes in seconds

## 🎯 Goal
Generate **QR codes** in batch — custom colors, logos, formats, and sizes for URLs, contact cards, WiFi credentials, etc.

## 📝 Prompt Template
```
Using Colab MCP, create a QR code generator notebook.
1. Install qrcode[pil]. Generate basic QR from URL.
2. Custom: Colors, background, error correction levels
3. Logo: Embed logo in center of QR code
4. Batch: Generate QR codes from CSV of URLs (100+ codes)
5. Types: URL, vCard (contact), WiFi, Phone, Email, Location
6. Export: ZIP of all QR codes + index CSV to Drive
```

## 💻 Key Output
```python
import qrcode
qr = qrcode.make("https://example.com")
# Batch: Generated 200 QR codes in 3.4s
# Custom: blue on white with company logo, 300x300px
```

## 🔗 Related: [Batch Image Processor](../google-integration/batch-image-processor.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
