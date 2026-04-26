# Model Notes — Vision AI Strategy for Mood Mirror

Notes on pre-trained models, model selection strategy, and the on-device vs offloaded inference split for the reCamera-based Mood Mirror system.

---

## On-Device Model (reCamera SG2002)

The reCamera ships with **Ultralytics YOLO11n** pre-installed and runs on a RISC-V SoC delivering 1 TOPS at INT8.

### Recommended on-device tasks

| Task | Model Type | Notes |
|---|---|---|
| Person detection + counting | YOLO11n (default) | Pre-installed, ready to use |
| Face detection | YOLO11n-face or RetinaFace (quantised) | Needs export to SG2002-compatible format |
| Age group estimation | MobileNetV3 or EfficientNet-Lite (quantised) | Lightweight classifier on top of detected faces |
| Gender classification | MobileNetV2 (quantised) | Often bundled with age estimation models |
| Object detection (bags, strollers, balloons) | YOLO11n with custom classes | Fine-tune on relevant object classes |

### Quantisation target
All on-device models should be exported to **INT8** format compatible with the SG2002 NPU. Seeed's SOPHGO SDK provides the toolchain for this conversion from PyTorch/ONNX.

---

## Offloaded Models (Home Assistant / Local Server)

More compute-intensive inference runs on the MQTT subscriber side.

### Recommended offloaded tasks

| Task | Model / Approach | Notes |
|---|---|---|
| Emotion classification | AffectNet-trained ResNet50 or EfficientNet | 7-class (happy, sad, angry, neutral, etc.) |
| Dress code classification | CLIP zero-shot classification | Prompt: "formal attire", "sportswear", "casual" etc. |
| Gait / posture analysis | MediaPipe Pose or OpenPose | Requires pose skeleton from reCamera video stream |
| Group cohesion scoring | Proximity clustering on bounding box centroids | Simple geometric computation, no heavy model needed |
| Occasion type inference | Rule-based or lightweight MLP on feature vector | Feeds from Stage 1 of decision matrix |
| Menu recommendation | Weighted scoring (see decision matrix) | Deterministic, no model needed beyond Stage 2 matrix |

---

## Pre-Trained Models of Interest

### AffectGPT
Largest descriptive emotion model — 115K samples, 2K+ fine-grained emotion categories across audio/video.
- GitHub: https://github.com/zeroQiaoba/AffectGPT
- Use case: Server-side emotion classification from reCamera video stream

### MERTools
Baseline models for the MER2025 emotion recognition challenge.
- GitHub: https://github.com/zeroQiaoba/MERTools
- Use case: Benchmarking emotion classification accuracy

### CLIP (OpenAI)
Vision-language model useful for zero-shot food preference and dress code classification without fine-tuning.
- Hugging Face: https://huggingface.co/openai/clip-vit-base-patch32
- Use case: Dress code inference; food image → preference mapping

### FER+ / AffectNet Models (Hugging Face)
Ready-to-use facial emotion recognition models.
- Search: https://huggingface.co/models?search=emotion+recognition
- Recommended: `j-hartmann/emotion-english-distilroberta-base` (text); look for `fer` or `affectnet` for vision

---

## Model Pipeline Strategy

```
Stage 1 — reCamera (edge, 1 TOPS INT8)
  YOLO11n → persons, faces, objects
  MobileNet → age group, gender per face
  Output: raw_attributes JSON → MQTT

Stage 2 — Local Server (offloaded)
  ResNet/EfficientNet → emotion per face
  CLIP → dress code classification
  MediaPipe → posture/gait
  Proximity clustering → cohesion score

Stage 3 — Aggregator (Node-RED / Python)
  Decision matrix scoring
  Hard rule application
  Confidence gating
  Output: menu_recommendation JSON → MQTT
```

---

## Training Data Recommendations

If fine-tuning is needed for restaurant-specific deployment:

| Target | Recommended Base Dataset | Fine-tune On |
|---|---|---|
| Food preference from appearance | CROCUFID (840 images + affective ratings) | Restaurant-specific menu images |
| Group emotion | AMIGOS, G-REx | Restaurant entry footage (collect with consent) |
| Carry-in object detection | COCO (pre-trained) | Strollers, balloon, laptop, gym bag classes |
| Dress code | DeepFashion | Formal, casual, sportswear subsets |

---

## Notes on Bias and Fairness

- Age and gender models trained on Western datasets may underperform on South African demographic distributions. Consider local fine-tuning data collection.
- Gender classification should be treated as a weak signal only (low weight in scoring matrix) and never used as a sole determinant.
- All inference outputs are probabilistic suggestions to staff — not deterministic decisions. Human override is always the final authority.

---

*See also: [Dataset Index](../datasets/dataset_index.md) · [Decision Matrix](../demographics/decision_matrix.md)*
