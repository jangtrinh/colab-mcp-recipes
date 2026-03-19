# Recipe: Live Coding Workshop Kit

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Tags:** `workshop`, `live`, `teaching`, `collaboration`
> **Colab Advantage:** 👥 Real-time collaboration — students follow along in the same notebook

## 🎯 Goal
Create a **live coding workshop setup** — templated notebooks, student progress tracking, and live Q&A integration for teaching sessions.

## 📝 Prompt Template
```
Using Colab MCP, create a workshop kit notebook.
**Topic:** [TOPIC] **Duration:** [60 | 90 | 120 min]
1. Template: Create instructor and student versions
2. Sections: Theory (markdown), Demo (pre-filled code), Exercise (empty cells)
3. Progress: Checkpoints with assert statements for self-verification
4. Timer: Visual countdown for each exercise section
5. Solutions: Hidden cells that can be revealed
6. Feedback: In-notebook survey at the end
```

## 💻 Key Output
```python
# Workshop Kit Generated:
# ✅ instructor_version.ipynb (all solutions visible)
# ✅ student_version.ipynb (exercise cells empty)
# ✅ 8 sections with checkpoints
# ✅ Estimated time: 90 min
```

## 🔗 Related: [Tutorial Generator](tutorial-generator.md) · [Quiz Maker](quiz-maker.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
