# 🫀 CardioMorph: ECG Beat Detection & Classification

Heartbeat detection using **mathematical morphology** (no deep learning) followed by four-class beat classification, on the **MIT-BIH Arrhythmia** database.

## 🎯 Results

**Detection** (tuned on 22 patients, tested on 22 different patients)

| Metric | Value |
|---|---|
| Beats found (recall) | 98.7% |
| Correct detections (precision) | 99.7% |
| F1-score | 0.992 |

**Classification** (normal, supraventricular, ventricular, fusion beats)

| Model | Macro-F1 |
|---|---|
| Random Forest | **0.51** |
| 1D CNN | 0.42 |

> Random Forest gave the best performance. Class imbalance (few fusion beats) limits the macro-F1.

## 🧪 Methodology
- Patients strictly separated between tuning and testing (no data leakage)
- Pipeline: filtering → mathematical morphology → peak detection → feature extraction → classification

## 🚀 Getting Started
```bash
git clone https://github.com/ROUA329/CardioMorph.git
cd CardioMorph
pip install -r requirements.txt
jupyter notebook   # TODO: name of the main notebook
```

## 📈 Figures
<!-- TODO: ECG with detected peaks, confusion matrix -->

## ⚠️ Disclaimer
Academic project, not clinically validated.
