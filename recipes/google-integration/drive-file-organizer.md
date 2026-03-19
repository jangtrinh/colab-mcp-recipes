# Recipe: Drive File Organizer

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `drive`, `organize`, `files`, `automation`
> **Colab Advantage:** 🔗 Native Google Drive mount — direct filesystem access

## 🎯 Goal
**Auto-organize** Google Drive files — sort by type, date, size; detect duplicates; generate directory reports.

## 📝 Prompt Template
```
Using Colab MCP, create a Drive organizer notebook.
1. Mount Drive, scan target folder recursively
2. Report: File count by type, size distribution, oldest/newest
3. Organize: Move files into folders by type (images/, docs/, videos/)
4. Duplicates: Find by hash comparison, list for review
5. Large Files: Identify files > 100MB
6. Rename: Batch rename with pattern (date prefix, sanitize names)
7. Export: Organization report CSV
```

## 💻 Key Output
```python
from google.colab import drive
drive.mount('/content/drive')
# Scanned: 2,847 files in /MyDrive/Downloads/
# By type: images (1,200), docs (450), videos (89), other (1,108)
# Duplicates found: 34 pairs (saving 2.1 GB)
# Large files: 12 files > 100MB (total 4.8 GB)
```

## 🔗 Related: [Batch Image Processor](batch-image-processor.md) · [PDF Merger](pdf-merger-splitter.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
