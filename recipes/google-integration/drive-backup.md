# Recipe: Drive Backup Automation

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `drive`, `backup`, `archive`, `zip`
> **Colab Advantage:** 🔗 Native Drive mount + cloud storage for backup processing

## 🎯 Goal
**Automated backups** — compress, encrypt, and archive folders from Google Drive with versioning and scheduling.

## 📝 Prompt Template
```
Using Colab MCP, create a Drive backup notebook.
1. Mount Drive, select source folder
2. Compress: Create timestamped ZIP archive
3. Verify: Check ZIP integrity, list contents
4. Versioning: Keep last 5 backups, delete older
5. Optional: Encrypt with password (pyminizip)
6. Report: Backup size, file count, duration
```

## 💻 Key Output
```python
import zipfile
from datetime import datetime
backup_name = f"backup_{datetime.now():%Y%m%d_%H%M}.zip"
# Created backup_20260319_0730.zip (2.1 GB, 1,847 files) in 45s
# Previous backups: 5 kept, 2 deleted
```

## 🔗 Related: [Drive File Organizer](drive-file-organizer.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
