# Demographic Attribute Detection Table

This table defines the visual attributes the inference model should detect from the camera feed at restaurant entry. Each attribute is linked to its detection method, possible values, and relevance to menu/food preference prediction.

---

## Attribute Reference Table

| Attribute | Detection Method | Categories / Values | Relevance to Food Order |
|---|---|---|---|
| **Age group** | Face age estimation model | Child (0–12), Teen (13–17), Young Adult (18–35), Middle-aged (36–55), Senior (55+) | Kids trigger children's menu; seniors lean toward lighter/softer dishes; young adults more adventurous |
| **Gender distribution** | Face gender classification | Male-skewed, Female-skewed, Mixed | Statistical correlator for protein-heavy vs lighter/salad preferences |
| **Party size** | Person detection + counting | 1, 2, 3–4, 5–8, 8+ | Solo = quick single dish; large group = sharing platters, set menus |
| **Party composition type** | Age/gender combination inference | Couple, Family with young children, All-male group, All-female group, Mixed adults, Corporate/colleagues | Strong predictor of meal occasion and spend level |
| **Presence of children** | Child age-bracket detection | None, 1 child, 2+ children | Triggers kid-friendly items, high chairs, simpler dishes |
| **Infant/toddler present** | Very small person or carried object detection | Yes / No | Almost guarantees request for plain/bland options, warm milk |
| **Dress code** | Clothing classification | Formal/business, Smart casual, Casual, Sportswear/gym, Uniform | Formal = business meal, higher spend, à la carte; gym wear = health-conscious, lighter fare |
| **Estimated group age spread** | Variance across detected ages | Narrow (same generation), Wide (multi-generational) | Multi-gen groups need broader menu coverage |
| **Mobility indicators** | Pose estimation | Walking aid (cane/walker), wheelchair, unassisted | Accessibility seating needs; softer food textures may be preferred |
| **Carry-in items** | Object detection | Baby stroller, sports bag, laptop bag, shopping bags, gift bags/balloons | Stroller = family; balloons = celebration; laptop = working lunch |
| **Group cohesion** | Proximity and clustering analysis | Tight cluster (close friends/family), Loose spread (colleagues/acquaintances) | Tight = sharing dishes likely; loose = individual orders more probable |
| **Arrival mode energy** | Gait speed + body posture | Rushed/hurried, Relaxed/leisurely, Tired/slow | Rushed = quick meal expectation; leisurely = full dining experience |

---

## On-Device vs Offloaded Split

Given the reCamera's 1 TOPS budget (SG2002), attributes are split across two processing stages:

### On-device (YOLO11n — reCamera)
- Age group estimation
- Gender classification
- Party size / person counting
- Child / infant detection
- Carry-in object detection (stroller, bags, balloons)

### Offloaded via MQTT (Home Assistant / local server)
- Dress code classification
- Gait speed and posture analysis
- Group cohesion / proximity scoring
- Final occasion type inference
- Score aggregation and menu ranking

---

## Notes on Temporal Averaging

Single-frame snapshots are unreliable for mood and posture signals. The model should average detections over a **5–10 second window** at the entry point to smooth out transient expressions (squinting from sunlight, mid-sentence face, etc.). Sequence-level features consistently outperform per-frame detections for group-level inference.

---

*See also: [Decision Matrix](decision_matrix.md)*
