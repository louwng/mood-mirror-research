# Decision Matrix — Group Menu Inference Model

A 5-stage reasoning pipeline that takes detected visual attributes from the reCamera feed and produces a ranked menu recommendation payload for staff or POS systems.

---

## Stage 1 — Occasion Classification

The first inference gate. All subsequent menu weighting flows from the occasion type determined here.

| Occasion Type | Trigger Signals | Menu Strategy |
|---|---|---|
| **Family meal** | Children present + wide age spread + stroller/bags | Broad menu, kids options, shareable mains |
| **Celebration** | Balloons/gifts detected + tight cohesion + formal/smart casual | Premium items, dessert, alcohol, set menus |
| **Business lunch** | Formal dress + laptop bags + loose cohesion + 2–4 pax | Efficient service, individual mains, no messy sharing dishes |
| **Romantic date** | 2 pax + mixed gender + smart casual + leisurely gait | Smaller portions, premium ingredients, wine pairing |
| **Friends casual** | Same age group + tight cohesion + casual dress + relaxed gait | Sharing platters, cocktails, street-food style |
| **Solo diner** | 1 person + laptop or phone + any dress | Quick single dish, likely off a set/express menu |
| **Senior outing** | Senior-dominant + mobility aids + slow gait | Softer textures, smaller portions, familiar cuisine |
| **Post-sport/gym** | Sportswear + young adult + high energy gait | High protein, large portions, smoothies/juices |
| **Quick work break** | Rushed gait + casual/uniform + solo or pair | Express menu, takeaway option, simple dishes |

---

## Stage 2 — Attribute Scoring Matrix

Each detected attribute contributes a weighted score to menu categories. The model sums scores across the group and ranks menu sections.

### Scoring Key
- **+3** Strong positive signal
- **+2** Moderate positive signal
- **+1** Weak positive signal
- **0** No signal
- **-1** Weak negative signal
- **-2** Moderate negative signal
- **-3** Strong suppressor

### Weight Tiers
- **High** — deterministic signals (child present, mobility aid, rushed gait)
- **Medium** — probabilistic signals (dress code, cohesion, carry-in items)
- **Low** — weak correlators (gender distribution alone)

| Detected Attribute | Weight | Comfort Food | Premium/Fine | Healthy/Light | Sharing Platters | Kids Menu | Express/Quick | Alcohol |
|---|---|---|---|---|---|---|---|---|
| Child present | High | +2 | -1 | 0 | +1 | +3 | 0 | -3 |
| Infant/toddler | High | +2 | -2 | 0 | 0 | +3 | 0 | -3 |
| Senior dominant | High | +3 | +1 | +1 | -1 | 0 | 0 | -1 |
| Formal dress | High | -1 | +3 | +1 | -1 | 0 | -1 | +2 |
| Sportswear | Medium | 0 | -2 | +3 | +1 | 0 | +1 | -2 |
| Casual dress | Low | +2 | -1 | 0 | +2 | 0 | +1 | +1 |
| Party size 5+ | High | +1 | 0 | 0 | +3 | 0 | -1 | +2 |
| Party size 1–2 | Medium | 0 | +2 | +1 | -2 | 0 | +2 | +1 |
| Celebration items | High | 0 | +3 | -1 | +2 | 0 | -2 | +3 |
| Laptop/work bag | Medium | 0 | 0 | +1 | -2 | 0 | +3 | -2 |
| Rushed gait | High | 0 | -2 | 0 | -2 | 0 | +3 | -2 |
| Leisurely gait | Medium | +1 | +2 | 0 | +1 | 0 | -2 | +2 |
| Tired/slow gait | Medium | +3 | 0 | 0 | 0 | 0 | +1 | -1 |
| Tight cohesion | Medium | +1 | 0 | 0 | +3 | 0 | -1 | +1 |
| Loose cohesion | Medium | 0 | +1 | +1 | -2 | 0 | +2 | 0 |
| Mixed gender group | Low | 0 | +1 | +1 | +1 | 0 | 0 | +1 |
| All-male group | Low | +2 | 0 | -1 | +2 | 0 | 0 | +2 |
| All-female group | Low | 0 | +1 | +2 | +1 | 0 | 0 | +1 |
| Multi-generational | Medium | +2 | 0 | 0 | +2 | +1 | -1 | 0 |
| Mobility aid | Medium | +2 | +1 | +1 | -1 | 0 | 0 | -1 |

---

## Stage 3 — Score Aggregation Logic

### Pseudocode

```python
# Initialise category scores
category_scores = {
    "comfort_food": 0,
    "premium_fine": 0,
    "healthy_light": 0,
    "sharing_platters": 0,
    "kids_menu": 0,
    "express_quick": 0,
    "alcohol": 0
}

# Sum weighted scores from all detected attributes
for attribute in detected_attributes:
    weight_multiplier = {"High": 1.5, "Medium": 1.0, "Low": 0.5}[attribute.weight]
    for category in category_scores:
        category_scores[category] += matrix[attribute][category] * weight_multiplier

# Normalise to 0–100
max_score = max(category_scores.values())
for category in category_scores:
    category_scores[category] = round((category_scores[category] / max_score) * 100)

# Apply hard rules (see below)
apply_hard_rules(detected_attributes, category_scores)

# Rank
ranked = sorted(category_scores.items(), key=lambda x: x[1], reverse=True)
top_3 = ranked[:3]
```

### Hard Rules (override scoring)

These are non-negotiable and applied after scoring regardless of numeric result:

| Condition | Hard Rule |
|---|---|
| Child or infant detected | Alcohol score → 0; Kids menu always surfaced in top 3 |
| Mobility aid detected | Flag kitchen for texture/portion accommodation |
| Party size 8+ | Auto-flag for set menu / group booking workflow |
| Rushed gait + solo | Surface express/set lunch menu first regardless of other scores |
| Celebration items detected | Surface dessert menu + push alert to floor staff |

---

## Stage 4 — MQTT Output Payload

The model emits a structured JSON payload the moment the group is detected at entry. This payload is consumed by Home Assistant, a Node-RED flow, or a POS integration.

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

*Full JSON schema: see [pipeline/mqtt_payload_schema.json](../pipeline/mqtt_payload_schema.json)*

---

## Stage 5 — Confidence Gating

Before firing the recommendation, a confidence threshold prevents misfires on ambiguous or low-quality detections.

| Confidence Level | Condition | Action |
|---|---|---|
| **High (>80%)** | Occasion type clearly determined, 3+ corroborating attributes | Fire full recommendation to POS/staff display |
| **Medium (50–80%)** | Occasion type probable, 1–2 corroborating attributes | Surface top 2 categories only, flag as tentative |
| **Low (<50%)** | Conflicting or insufficient attributes | Default to full menu, log attributes for model retraining |
| **Conflicting signals** | Hard rules contradict scoring (e.g. formal dress + stroller) | Log conflict, present balanced menu, alert staff for manual assessment |

---

## Pipeline Architecture Summary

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

*See also: [Attribute Table](attribute_table.md) · [MQTT Schema](../pipeline/mqtt_payload_schema.json)*
