# Recipe: Text-to-Speech (TTS) Generator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Audio AI
> **Tags:** `tts`, `bark`, `speech-synthesis`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — TTS models like Bark need GPU for real-time generation

## 🎯 Goal

Generate **natural-sounding speech** from text using state-of-the-art TTS models — with multiple voices, languages, and audio effects.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a text-to-speech notebook.

**Text:** [TEXT_TO_SPEAK or "generate narration for a blog post"]
**Voice:** [male | female | specific speaker preset]

1. Setup: Install bark (suno-ai/bark), scipy. Verify GPU.
2. Quick Demo: Generate speech from 3 sample sentences
   - Play audio inline with IPython.display.Audio
   - Show generation time vs audio duration
3. Voice Gallery: Generate same text with 5 different speaker presets
   - English, Chinese, French, German, Japanese
4. Long-form: Handle text longer than model context
   - Split into sentences, generate chunks, concatenate
   - Add natural pauses between sentences
5. Effects: Apply audio post-processing
   - Speed adjustment
   - Background music mixing
   - Noise reduction
6. Export: Save as WAV and MP3 to Google Drive

Bark can also generate music and sound effects — demo this too.
```

## 💻 Key Output

```python
from bark import generate_audio, preload_models, SAMPLE_RATE
from scipy.io.wavfile import write

preload_models()
audio = generate_audio("Hello! This is an AI-generated voice.", history_prompt="v2/en_speaker_6")
write("output.wav", SAMPLE_RATE, audio)
# Generated 3.2 seconds of audio in 1.1s (2.9x realtime on T4)
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Audiobook** | `"Generate chapter-by-chapter audiobook from text file"` |
| **Podcast intro** | `"Create a podcast-style intro with music + voice"` |
| **Coqui TTS** | `"Use Coqui TTS for more voice cloning options"` |

## 🔗 Related: [Speech-to-Text Whisper](speech-to-text-whisper.md) · [Music Generation](music-generation.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
