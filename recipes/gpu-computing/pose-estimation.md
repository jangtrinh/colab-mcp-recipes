# Recipe: Pose Estimation (MediaPipe)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Computer Vision
> **Tags:** `pose`, `mediapipe`, `skeleton`, `body-tracking`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — real-time pose estimation on video requires GPU acceleration

## 🎯 Goal

Detect **human body poses** in images and videos — extract skeleton keypoints, analyze movements, and create pose visualizations.

## 📝 Prompt Template

```
Using Colab MCP with GPU runtime, create a pose estimation notebook.

**Input:** [IMAGE_URL, VIDEO_URL, or "sample fitness video"]

1. Setup: Install mediapipe, opencv-python. Verify GPU.
2. Image Demo: Detect poses in 5 sample images
   - Draw skeleton overlay with joint connections
   - Print all 33 keypoint coordinates
3. Video Processing: Run on a video file
   - Extract poses frame-by-frame
   - Create annotated output video
   - Track joint angles over time
4. Analysis:
   - Movement range chart (joint angles over time)
   - Pose similarity scoring (compare two poses)
   - Exercise rep counter (detect up/down cycles)
5. Applications:
   - Yoga pose correctness checker
   - Dance move comparison
   - Physical therapy range-of-motion tracker
6. Export: Save annotated video + keypoint CSV to Drive
```

## 💻 Key Output

```python
import mediapipe as mp
pose = mp.solutions.pose.Pose(model_complexity=2)
results = pose.process(image_rgb)
# Detected 33 keypoints with confidence > 0.9
# Left elbow angle: 145°, Right knee angle: 92°
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Hand tracking** | `"Add hand landmark detection for sign language"` |
| **Face mesh** | `"Add 468-point face mesh detection"` |
| **3D pose** | `"Use MoveNet Thunder for 3D pose estimation"` |

## 🔗 Related: [Object Detection YOLO](object-detection-yolo.md) · [Video Classification](video-classification.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
