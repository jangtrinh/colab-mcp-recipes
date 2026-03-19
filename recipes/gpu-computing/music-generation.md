# Recipe: Music Generation with MusicGen

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Audio AI
> **Tags:** `musicgen`, `audio`, `meta`, `generation`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — MusicGen models require 6-10GB VRAM

## 🎯 Goal

Generate **original music** from text descriptions using Meta's MusicGen — create background tracks, jingles, and sound effects for any project.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a music generation notebook.

1. Setup: Install audiocraft (Meta). Verify GPU, load musicgen-medium.
2. Generate: Create 5 music clips from text prompts:
   - "upbeat electronic dance music with synth leads"
   - "calm acoustic guitar with soft piano"
   - "epic orchestral film score with drums"
   - "lo-fi hip hop beat with vinyl crackle"
   - "jazz piano trio with walking bass"
3. Controls: Demonstrate parameter tuning
   - Duration: 5s, 15s, 30s
   - Temperature: low (safe) vs high (creative)
   - Top-k and top-p sampling
4. Melody Conditioning: Generate music conditioned on a hummed/sung melody
5. Batch: Generate 10 variations from one prompt
6. Export: Save as WAV + MP3 to Google Drive
   - Display spectrograms for each clip

Play all audio inline with waveform visualization.
```

## 💻 Key Output

```python
from audiocraft.models import MusicGen
model = MusicGen.get_pretrained('facebook/musicgen-medium', device='cuda')
model.set_generation_params(duration=15)
audio = model.generate(["lo-fi hip hop beat with vinyl crackle and rain sounds"])
# Generated 15s of music in 8.3s on T4 GPU
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Longer tracks** | `"Generate 60s tracks using musicgen-large"` |
| **Sound effects** | `"Generate sound effects: thunder, footsteps, crowd"` |
| **Video soundtrack** | `"Create background music matching video mood"` |

## 🔗 Related: [Text-to-Speech](text-to-speech.md) · [Speech-to-Text Whisper](speech-to-text-whisper.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
