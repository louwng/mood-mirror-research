# Dataset Index — Food, Mood & Affective Computing

Curated list of publicly available datasets relevant to the Mood Mirror research: linking computer vision, emotion/mood detection, and food preference.

---

## Primary Datasets (Food + Emotion)

### CROCUFID
**CROss-CUltural Food Image Database**

| Field | Detail |
|---|---|
| Content | 840 images (479 food, 165 non-food) from Western and Asian cuisines |
| Labels | Valence, arousal, desire-to-eat, perceived healthiness, familiarity |
| Participants | UK (n=266), North America (n=275), Japan (n=264) |
| Access | Freely available — no request required |
| Relevance | Direct: food images rated by emotional/affective response |

**Links**
- Dataset download: https://osf.io/5jtqx/
- Paper (PMC full text): https://pmc.ncbi.nlm.nih.gov/articles/PMC6355693/
- PubMed: https://pubmed.ncbi.nlm.nih.gov/30740078/

---

### FOODEEG
**Open dataset of EEG and behavioural responses to food images**

| Field | Detail |
|---|---|
| Content | EEG recordings + normative ratings across 22 food attributes |
| Labels | Hedonic properties (tastiness, willingness to eat, valence, arousal), emotional, taste, nutritional |
| Relevance | Links neural/emotional response directly to food image perception |
| Status | Preprint (2025) |

**Links**
- Preprint: https://www.biorxiv.org/content/10.1101/2025.11.07.687287

---

### Food-pics / Food-pics Extended
**Image database for experimental research on eating and appetite**

| Field | Detail |
|---|---|
| Content | Large set of standardised food images with appetite and emotional ratings |
| Relevance | Companion resource to CROCUFID; widely used in neuro and behavioural research |
| Access | Registration required |

**Links**
- Official site: https://www.food-pics.de/

---

## Group Mood / Physiological Datasets

### G-REx
**Real-world Group physiological data for emotion recognition**

| Field | Detail |
|---|---|
| Content | 380+ hours, 190+ subjects, 31+ group movie sessions |
| Signals | Wrist-worn PPG and EDA (physiological) |
| Labels | Affective states in group settings with inter-subject context |
| Access | Restricted — access request form required |
| Relevance | Group-level mood, directly applicable to multi-person inference |

**Links**
- Dataset (Zenodo): https://zenodo.org/records/8136135
- Access request form: https://forms.gle/Md6GjifnJKKUHhMZ9
- Paper (Nature Scientific Data): https://www.nature.com/articles/s41597-023-02905-6
- PMC full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC10805784/

---

### AMIGOS
**Affect, Personality and Mood research on Individuals and GrOupS**

| Field | Detail |
|---|---|
| Content | EEG, ECG, GSR from individuals and groups watching video clips |
| Labels | Valence, arousal, dominance, personality traits |
| Access | EULA required — request via dataset page |
| Relevance | Group affective computing baseline dataset |

**Links**
- Official dataset page (QMUL): https://www.eecs.qmul.ac.uk/mmv/datasets/amigos/index.html
- Paper (IEEE Xplore): https://ieeexplore.ieee.org/document/8554112/
- Preprint (arXiv, free): https://arxiv.org/abs/1702.02510

---

## Computer Vision + Food Preference Models

### CLIP-based Individual Food Preference Model

| Field | Detail |
|---|---|
| Method | CLIP (Contrastive Language-Image Pre-Training) applied to food rating data |
| Dataset | 199 participants rating 896 food images |
| Output | Predicted individual food preferences; patterns linked to eating behaviour and mental health |
| Relevance | Shows how vision-language models can bridge food image → preference inference |

**Links**
- Paper (PLOS Digital Health, 2025): https://journals.plos.org/digitalhealth/article?id=10.1371/journal.pdig.0001044

---

### Facial Emotion During Eating (CV Study)

| Field | Detail |
|---|---|
| Method | Deep learning facial expression analysis during eating occasions |
| Base datasets | CK+ and FER2013 |
| Accuracy | 77% with fine-tuned VGG-16 |
| Relevance | Directly links facial CV to food emotional response |

**Links**
- Paper (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC10031178/

---

## Broader Emotion / Affective Datasets

### MER2025
Multi-modal emotion recognition challenge dataset (audio + video).
- Hugging Face: https://huggingface.co/datasets/MERChallenge/MER2025
- Baseline models: https://github.com/zeroQiaoba/MERTools

### AffectGPT / MER-Caption
Largest descriptive emotion dataset — 115K samples, 2K+ fine-grained emotion categories.
- GitHub: https://github.com/zeroQiaoba/AffectGPT

### DREAMER
EEG + ECG from 23 participants with self-assessed valence, arousal, dominance ratings.
- Via PhysioNet / standard academic request

---

## Dataset Discovery Resources

| Resource | URL | Notes |
|---|---|---|
| Papers With Code | https://paperswithcode.com | Links datasets to benchmark results and models |
| Hugging Face Datasets | https://huggingface.co/datasets | Search: "emotion", "food", "affective computing" |
| PhysioNet | https://physionet.org | Physiological signal datasets (WESAD, DEAP, etc.) |
| Nature Scientific Data | https://www.nature.com/sdata/ | Peer-reviewed dataset papers |
| Food Datasets Index | https://github.com/foodopendata/food-datasets | Crowdsourced list of all public food datasets |
| Image Emotion Datasets | https://github.com/haoyev5/Image-Emotion-Datasets | Curated list of affective image datasets |

---

*See also: [Model Notes](../models/model_notes.md)*
