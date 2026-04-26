# Mood Mirror — Research Repository

> Computer vision research underpinning the **Mood Mirror** project — a reCamera-based guest welcome sign that uses on-device vision AI to detect group mood and preferences at restaurant entry points.

This repository documents the research, datasets, decision models, and hardware notes developed in support of the [Seeed Studio Make a Sign Interactive Signage Contest 2026](https://louwng.github.io/signage-contest-2026) flagship entry.

---

## Project Overview

The Mood Mirror uses a **Seeed Studio reCamera** (SG2002 RISC-V SoC, 1 TOPS on-device AI) to analyse groups of diners as they enter a restaurant. By extracting demographic, affective, and social context signals from the camera feed, it infers the most likely food and menu preferences for the group — surfacing recommendations to staff or a POS system in real time via MQTT.

```
reCamera (on-device YOLO11)
    │
    ▼ MQTT JSON payload
Home Assistant / Local Server
    │
    ▼
Staff Display / POS System / ePaper Sign
```

---

## Repository Structure

```
mood-mirror-research/
│
├── README.md                        ← You are here
├── demographics/
│   ├── attribute_table.md           ← Detected visual attributes and relevance
│   └── decision_matrix.md           ← 5-stage reasoning / scoring model
├── datasets/
│   └── dataset_index.md             ← Curated dataset links with access notes
├── models/
│   └── model_notes.md               ← Pre-trained model options and strategies
├── recamera/
│   └── hardware_notes.md            ← Confirmed reCamera specs (SG2002, not Grove Vision AI V2)
├── pipeline/
│   └── mqtt_payload_schema.json     ← Stage 4 MQTT output JSON schema
└── docs/                            ← GitHub Pages rendered documentation
    ├── index.md
    ├── attribute_table.md
    ├── decision_matrix.md
    ├── datasets.md
    └── pipeline.md
```

---

## Key Research Questions

1. What visual attributes of a group entering a restaurant are predictive of food preferences?
2. Which publicly available datasets link computer vision, mood/emotion, and food preference?
3. How can a 1 TOPS edge device (reCamera SG2002) perform meaningful group demographic inference?
4. What is the optimal on-device vs offloaded split for the inference pipeline?

---

## Hardware Platform

| Component | Detail |
|---|---|
| Camera | Seeed Studio reCamera (SG2002 RISC-V SoC) |
| AI Performance | 1 TOPS on-device |
| Resolution | 5MP @ 30FPS (OV5647 / IMX335 sensor) |
| OS | reCamera OS (Linux buildroot) |
| Inference Framework | Ultralytics YOLO11n (pre-installed) |
| Flow Engine | Node-RED (on-device) |
| Output | MQTT → Home Assistant / POS |

---

## Author

**Nico** · [@louwng](https://github.com/louwng) · Cape Town, South Africa  
Part of the [Seeed Studio Make a Sign 2026 Contest Entry](https://louwng.github.io/signage-contest-2026)

---

## Licence

Research content in this repository is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution appreciated.
#
