# Recipe: OCR Pipeline (Tesseract + EasyOCR)

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Category:** Computer Vision
> **Tags:** `ocr`, `text-extraction`, `tesseract`, `easyocr`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — EasyOCR deep learning models run 5x faster on GPU

## 🎯 Goal

Extract **text from images** — receipts, documents, signs, screenshots — with support for 80+ languages and structured output.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create an OCR pipeline notebook.

**Input:** [IMAGE_URLS or "invoice images from Drive"]

1. Setup: Install easyocr, pytesseract. Verify GPU.
2. Compare: Run both Tesseract and EasyOCR on same images
3. Preprocessing: Deskew, denoise, binarize for better accuracy
4. Batch: Process folder of document images
5. Structured Output: Extract fields (date, amount, vendor) as JSON
6. Multi-language: Demo with English, Chinese, Japanese documents
7. Export: Save extracted text as CSV/JSON
```

## 💻 Key Output

```python
import easyocr
reader = easyocr.Reader(['en'], gpu=True)
results = reader.readtext('receipt.jpg')
# Extracted 23 text blocks in 0.8s
# "TOTAL: $42.99" (confidence: 0.98)
```

## 🔗 Related: [Document Layout Analysis](document-layout-analysis.md) · [Vision-Language Model](../generative-ai/vision-language-model.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
