# Recipe: PDF Merger & Splitter

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `pdf`, `pypdf`, `merge`, `split`
> **Colab Advantage:** 🔗 Drive mount for processing Drive PDFs + cloud RAM for large files

## 🎯 Goal
**Merge, split, and manipulate PDFs** — combine multiple PDFs, extract pages, add watermarks, and compress.

## 📝 Prompt Template
```
Using Colab MCP, create a PDF manipulation notebook.
1. Mount Drive, list PDFs in target folder
2. Merge: Combine multiple PDFs into one (ordered)
3. Split: Extract specific page ranges
4. Rotate: Fix rotated pages
5. Watermark: Add text/image watermark to all pages
6. Compress: Reduce PDF file size
7. Metadata: Read/write PDF metadata (title, author)
8. Export: Save processed PDFs to Drive
```

## 💻 Key Output
```python
from pypdf import PdfMerger, PdfReader, PdfWriter
merger = PdfMerger()
for pdf in sorted(pdf_files): merger.append(pdf)
merger.write('combined.pdf')
# Merged 12 PDFs (287 pages total) → combined.pdf (45 MB)
```

## 🔗 Related: [Drive File Organizer](drive-file-organizer.md) · [LaTeX Document Generator](../data-science/latex-document-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
