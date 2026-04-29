# Benchmarking EEG-Based Authentication at Clinical Scale
## A Reproducibility Study on 2,993 Recordings

**Author:** Akintoye Oyedola  
**Affiliation:** School of Computing, University of North Florida  
**Submitted to:** Biomedical Signal Processing and Control (Elsevier)

---

## Overview

EEG-based biometric authentication systems consistently report 94–99\% accuracy in the literature, yet these results come from small, controlled datasets of fewer than 50 subjects. No study has tested whether these high accuracy scores hold when the subject pool grows from dozens to clinical scale.

This repository contains the code used to conduct a two-stage reproducibility study:

1. **TUABEXB benchmark** — Five representative EEG authentication studies were replicated on a 2,993-record subset of the TUABEXB clinical corpus under identical subject-disjoint 5-fold cross-validation. All five showed accuracy drops of 13–20 percentage points compared to originally reported values.

2. **SEED protocol analysis** — Wang et al.'s (2020) DE-CNN experiment was replicated on the original SEED dataset, replacing their cross-emotion protocol with subject-disjoint evaluation. Accuracy collapsed from the reported 99.7\% to 39.93\%, revealing a 59.77 percentage point protocol effect.

### Key Results

| Model | TUABEXB Accuracy | vs. Originally Reported |
|---|---|---|
| EEGNet Baseline (ours) | **83.46\% ± 0.95\%** | — |
| Stergiadis et al. (2022) | 82.06\% ± 0.97\% | ↓ 16.64pp from 98.7\% |
| Wang et al. (2020) | 81.72\% ± 2.04\% | ↓ 17.98pp from 99.7\% |
| Yu et al. (2019) | 81.26\% ± 0.46\% | ↓ 13.04pp from 94.3\% |
| Hybrid Fusion (ours) | 81.19\% ± 0.75\% | — |
| ResNet18 Standalone (ours) | 79.62\% ± 0.81\% | — |
| Yap et al. (2023) | 79.55\% ± 1.14\% | ↓ 17.95pp from 97.5\% |
| Alsumari et al. (2023) | 78.85\% ± 0.66\% | ↓ 20.35pp from 99.2\% |

---

## Repository Structure

```
├── notebooks/
│   ├── 01_dataset_pipeline.ipynb      # TUABEXB download and path-linking
│   ├── 02_eegnet_baseline.ipynb       # EEGNet baseline training (75\% → 83.46\%)
│   ├── 03_replication_study.ipynb     # Five-study replication on TUABEXB
│   └── 04_seed_replication.ipynb      # SEED protocol effect analysis
├── requirements.txt
└── README.md
```

---

## Datasets

### TUABEXB (Temple University Hospital Abnormal EEG Corpus — Balanced)
- **Access:** Application required at https://isip.piconepress.com/projects/tuh_eeg/
- **Size used:** 2,993 recordings (1,521 normal, 1,472 abnormal) out of 8,879 available
- **Note:** The remaining recordings could not be indexed due to a mismatch between server-side absolute paths in the CSV metadata and locally downloaded filenames. See `01_dataset_pipeline.ipynb` for details.

### SEED (SJTU Emotion EEG Dataset)
- **Access:** Application and license agreement required at https://bcmi.sjtu.edu.cn/home/seed/
- **Features used:** Pre-computed Differential Entropy (DE) features from `ExtractedFeatures_1s`, using `de_LDS` keys (LDS-smoothed), as used by Wang et al. (2020)
- **Size:** 45 subject-session files, 152,730 one-second windows total

---

## Setup

All experiments were run on Google Colab with an NVIDIA H100 GPU. The notebooks are designed to run in Colab with Google Drive for storage.

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Order

Run notebooks in order:

1. `01_dataset_pipeline.ipynb` — Download TUABEXB and generate the dataset CSV
2. `02_eegnet_baseline.ipynb` — Train EEGNet baseline and verify the normalization finding
3. `03_replication_study.ipynb` — Run all five study replications on TUABEXB
4. `04_seed_replication.ipynb` — Run SEED protocol effect analysis

---

## Pre-processing Pipeline

All experiments share the same standardized pipeline (Section 3.3 of the paper):

1. **Channel selection:** 21-channel International 10-20 montage
2. **Resampling:** 100 Hz
3. **Bandpass filtering:** 1–40 Hz (MNE-Python, IIR filter)
4. **Artifact rejection:** ±800 µV clipping
5. **Per-channel z-score normalization:** Zero mean, unit variance prior to tensor serialization

> **Key finding:** Step 5 alone improved EEGNet accuracy from 75.00\% to 83.46\% (+8.46pp) without any architectural change.

---

## Model Configurations

All hyperparameters are documented in Table 2 of the paper and in the configuration cell of each notebook.

| Model | Key Parameters |
|---|---|
| EEGNet | F1=8, D=2, F2=16, kernel=50, dropout=0.50, lr=1e-3 |
| ResNet18 | ImageNet pretrained, RGB→grayscale, 1–40 Hz, 1s windows, 50\% overlap |
| CNN-LSTM | 3 CNN layers (32,64,128), 2 BiLSTM layers (hidden=64), Adam lr=1e-3 |

---

## Citation

If you use this code, please cite:

```
Oyedola, A. (2025). Benchmarking EEG-Based Authentication at Clinical Scale:
A Reproducibility Study on 2,993 Recordings.
Biomedical Signal Processing and Control.
```

---

## Declaration

Claude (Anthropic, claude.ai) was used to assist with Python code development, debugging, and visualization scripts. All code was reviewed, tested, and validated by the author. The AI tool was not used to generate text or analysis in the associated manuscript.
