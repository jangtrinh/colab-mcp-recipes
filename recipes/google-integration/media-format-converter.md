# Recipe: Media Format Converter

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `ffmpeg`, `conversion`, `video`, `audio`
> **Colab Advantage:** 🔗 ffmpeg pre-installed + Drive for large media files

## 🎯 Goal
**Convert media formats** — video/audio transcoding, compression, and extraction using ffmpeg on Colab's cloud.

## 📝 Prompt Template
```
Using Colab MCP, create a media converter notebook.
1. Mount Drive, scan media folder
2. Video: MP4↔MOV↔AVI↔WEBM conversion, H.264/H.265 encoding
3. Audio: Extract audio from video, MP3↔WAV↔FLAC↔OGG
4. Compression: Reduce video size by 50-80% with CRF tuning
5. Thumbnails: Extract frame at specific timestamp from videos
6. Batch: Process all videos in folder with same settings
7. GIF: Video clip → optimized GIF (with palette generation)
8. Export: Converted files to Drive, size comparison report
```

## 💻 Key Output
```python
!ffmpeg -i input.mov -c:v libx264 -crf 23 -preset medium output.mp4
# Converted: 1080p MOV (2.8 GB) → MP4 (680 MB) in 3min
# Quality: visually identical | Size reduction: 76%
```

## 🔗 Related: [Batch Image Processor](batch-image-processor.md) · [Speech-to-Text](../gpu-computing/speech-to-text-whisper.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
