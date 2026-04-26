---
layout: default
title: Pipeline & MQTT Schema
---

# Pipeline & MQTT Payload Schema

The Mood Mirror pipeline runs in two stages — on-device inference on the reCamera, and aggregation/scoring on a local server or Home Assistant instance.

---

## Architecture

```
reCamera SG2002 (on-device YOLO11n)
  ├── Face detection → age group, gender
  ├── Person counting → party size
  ├── Object detection → carry-in items
  └── MQTT publish → raw_attributes topic

Home Assistant / Node-RED (aggregator)
  ├── Subscribe raw_attributes
  ├── Stage 1: Occasion classification
  ├── Stage 2: Attribute scoring
  ├── Stage 3: Score aggregation + hard rules
  ├── Stage 4: Build JSON payload
  └── Stage 5: Confidence gate → publish menu_recommendation topic

Staff Display / POS
  └── Subscribe menu_recommendation → render suggestion
```

---

## MQTT Topics

| Topic | Publisher | Subscriber | Content |
|---|---|---|---|
| `moodmirror/raw_attributes` | reCamera | HA Aggregator | Detected attribute list per group |
| `moodmirror/menu_recommendation` | HA Aggregator | Staff display / POS | Full scored recommendation payload |
| `moodmirror/staff_alert` | HA Aggregator | Staff notification | Human-readable alert string only |

---

## Example Payload

```json
{
  "group_id": "T04_1523",
  "timestamp": "2026-04-26T15:23:41+02:00",
  "party_size": 5,
  "occasion_type": "Family meal",
  "age_spread": "wide",
  "detected_attributes": [
    "children_present",
    "stroller_detected",
    "casual_dress",
    "tight_cohesion",
    "leisurely_gait"
  ],
  "top_menu_categories": [
    {"category": "Sharing Platters", "score": 84},
    {"category": "Kids Menu", "score": 79},
    {"category": "Comfort Food", "score": 71}
  ],
  "hard_flags": [
    "kids_menu_required",
    "suppress_alcohol"
  ],
  "staff_alert": "Family group, 2 children detected — suggest high chair and kids menu",
  "confidence": "high",
  "inference_source": "recamera_sg2002 + ha_aggregator"
}
```

Full JSON schema: [mqtt_payload_schema.json](https://github.com/louwng/mood-mirror-research/blob/main/pipeline/mqtt_payload_schema.json)

---

*Back to [Home](index)*
