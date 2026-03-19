# Recipe: Speech-to-Text with Whisper

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Category:** Audio AI
> **Tags:** `whisper`, `speech-to-text`, `transcription`, `openai`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — Whisper large-v3 needs 10GB VRAM, fits perfectly on T4

## 🎯 Goal

Transcribe **audio/video files** to text using OpenAI's Whisper — with timestamps, speaker diarization, and subtitle generation. Supports 99+ languages.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a Whisper transcription notebook.

**Audio:** [AUDIO_URL or "upload from Drive"]
**Language:** [auto-detect | specific language code]

1. Setup: Install openai-whisper, ffmpeg. Verify GPU.
2. Transcribe: Run Whisper (large-v3 model) on the audio
   - Show: full text, segments with timestamps, detected language
   - Print processing speed (audio duration vs processing time)
3. Output Formats:
   - Plain text transcript
   - SRT subtitle file
   - VTT subtitle file
   - JSON with word-level timestamps
4. Analysis:
   - Word frequency analysis
   - Speaking pace (words per minute)
   - Silence detection
5. Batch Mode: Transcribe multiple files from a Drive folder
6. Export: Save all formats to Google Drive
```

## 💻 Key Output

```python
import whisper
model = whisper.load_model("large-v3", device="cuda")
result = model.transcribe("podcast.mp3")

# Processing: 45min audio → transcribed in 3min 12s (14x realtime on T4)
# Language: English (confidence: 0.98)
# Segments: 312 segments, 8,234 words

print(result["segments"][0])
# {'start': 0.0, 'end': 4.8, 'text': ' Welcome to the show, today we...'}
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **YouTube video** | `"Download audio from YouTube URL [URL] using yt-dlp"` |
| **Translation** | `"Translate non-English audio to English"` |
| **Speaker diarization** | `"Add pyannote for speaker identification"` |
| **faster-whisper** | `"Use faster-whisper (CTranslate2) for 4x speed"` |

## 🔗 Related: [Text-to-Speech](text-to-speech.md) · [Music Generation](music-generation.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
