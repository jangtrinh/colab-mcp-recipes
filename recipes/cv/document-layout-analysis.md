# Recipe: Document Layout Analysis

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `document`, `layout`, `detectron2`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — layout detection models need GPU for practical speed

## 🎯 Goal
Analyze **document structure** — detect titles, paragraphs, tables, figures, and headers in scanned documents or PDFs, then extract structured content.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a document layout analysis notebook.
1. Setup: Install layoutparser, detectron2. Load PubLayNet model.
2. Analyze: Detect layout elements in 5 document images
   - Show bounding boxes: title, text, table, figure, list
3. Table Extraction: Detect tables → OCR → pandas DataFrame
4. Reading Order: Determine correct text flow across columns
5. Batch: Process multi-page PDF (convert to images, analyze each)
6. Export: Structured JSON with content + layout coordinates
```

## 💻 Key Output
```python
import layoutparser as lp
model = lp.Detectron2LayoutModel("lp://PubLayNet/faster_rcnn")
layout = model.detect(image)
# Detected: 2 titles, 5 text blocks, 1 table, 3 figures
# Table extracted to DataFrame: 5 columns × 12 rows
```

## 🔗 Related: [OCR Pipeline](ocr-pipeline.md) · [Vision-Language Model](../generative-ai/vision-language-model.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
