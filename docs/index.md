---
layout: default
title: Mood Mirror Research
---

# Mood Mirror — Research Documentation

> Computer vision research underpinning the **Mood Mirror** project — a reCamera-based guest welcome sign using on-device vision AI to detect group mood and predict food preferences at restaurant entry.

This site documents the research developed by [@louwng](https://github.com/louwng) as part of the [Seeed Studio Make a Sign Interactive Signage Contest 2026](https://louwng.github.io/signage-contest-2026).

---

## Research Sections

| Section | Description |
|---|---|
| [Attribute Detection Table](attribute_table) | Visual attributes the model detects and their food preference relevance |
| [Decision Matrix](decision_matrix) | 5-stage reasoning model from raw attributes to menu recommendation |
| [Dataset Index](datasets) | Curated datasets linking food, mood, and computer vision |
| [Pipeline](pipeline) | MQTT payload schema and system architecture |

---

## Hardware Platform

The Mood Mirror runs on a **Seeed Studio reCamera** — a RISC-V SoC (SG2002) delivering 1 TOPS on-device AI at 5MP @ 30FPS, running Linux, Node-RED, and Ultralytics YOLO11 natively.

[View full hardware notes on GitHub](https://github.com/louwng/mood-mirror-research/blob/main/recamera/hardware_notes.md)

---

## Quick Architecture Overview

```
reCamera SG2002
  On-device YOLO11n
  Face + Person + Object detection
        │
        ▼ MQTT
Home Assistant Aggregator
  Emotion + Dress + Gait + Cohesion
  Decision Matrix → Menu Scores
        │
        ▼ MQTT
Staff Display / POS / ePaper Sign
```

---

*Repository: [github.com/louwng/mood-mirror-research](https://github.com/louwng/mood-mirror-research)*
