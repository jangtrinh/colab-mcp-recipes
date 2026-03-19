# Recipe: Face Detection & Recognition

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `face`, `deepface`, `recognition`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — face embedding models benefit from GPU acceleration

## 🎯 Goal
Detect faces, extract embeddings, and perform **face recognition/verification** — identify and cluster people across photo collections.

## 📝 Prompt Template
```
Using Colab MCP with GPU, create a face recognition notebook.
1. Setup: Install deepface, face_recognition. Verify GPU.
2. Detection: Detect all faces in images (show bounding boxes + confidence)
3. Verification: Compare two faces — same person? (with similarity score)
4. Recognition: Match faces against a known database
5. Analysis: Age, gender, emotion, ethnicity estimation
6. Clustering: Group unlabeled photos by person (face clusters)
7. Export: Save face crops + embeddings + labels to Drive
```

## 💻 Key Output
```python
from deepface import DeepFace
result = DeepFace.verify("img1.jpg", "img2.jpg")
# {"verified": True, "distance": 0.21, "threshold": 0.40, "model": "VGG-Face"}
analysis = DeepFace.analyze("photo.jpg", actions=["age", "emotion"])
# {"age": 28, "dominant_emotion": "happy", "emotion": {"happy": 94.2, ...}}
```

## 🔗 Related: [Image Segmentation SAM](image-segmentation-sam.md) · [Pose Estimation](../gpu-computing/pose-estimation.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
