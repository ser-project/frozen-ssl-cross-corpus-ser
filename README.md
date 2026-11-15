# Efficient Layer Selection and Downstream Architecture Design for Frozen SSL-Based Cross-Corpus Speech Emotion Recognition

Official code repository for the manuscript "Efficient Layer Selection and Downstream Architecture Design for Frozen SSL-Based Cross-Corpus Speech Emotion Recognition" 
## Overview

This repository provides a fully reproducible experimental pipeline for cross-corpus Speech Emotion Recognition (SER) using frozen Self-Supervised Learning (SSL) speech representations (WavLM, HuBERT, and wav2vec 2.0). The codebase covers standardized preprocessing across four benchmark datasets, speaker-disjoint cross-corpus evaluation splits (`CC2`, `CC3`, `CC4`), systematic evaluation of downstream classifier architectures, layer-wise representation analysis, statistical significance testing, and computational efficiency benchmarking.

## Repository Structure

```text
├── data/
│   ├── cc_splits.json                  # Speaker-disjoint train/val/test split definitions (CC2, CC3, CC4)
│   └── master_manifest.csv             # Unified metadata mapping (file ID, corpus, speaker ID, emotion label)
├── notebooks/
│   ├── 00_data_preparation/            # Dataset download, 16 kHz resampling, duration analysis, preprocessing & split verification
│   ├── 01_feature_extraction/          # Frozen SSL feature extraction (WavLM, HuBERT, wav2vec 2.0)
│   ├── 02_stage1_encoders/             # Stage 1: Comparison of frozen SSL backbones (H0 baseline)
│   ├── 03_stage2_architectures/        # Stage 2: Downstream architecture evaluation (H1 & H2v2)
│   ├── 04_stage3_layers/               # Stage 3: Layer-wise performance & statistical curve analysis
│   ├── 05_layer6_vs_weightedsum/       # Direct comparison between Layer 6 and learnable Weighted-Sum
│   └── 06_analysis/                    # Probes, t-SNE/UMAP, TOST/bootstrap tests, efficiency & baseline benchmarks
├── CITATION.cff                        # Citation metadata for academic referencing
├── LICENSE                             # MIT License
└── requirements.txt                    # Python package dependencies
```
## Datasets & Download Links

Due to dataset licensing restrictions, raw audio files are not distributed in this repository. All four benchmark datasets were retrieved from Kaggle via `kagglehub` (as implemented in `notebooks/00_data_preparation/01_download_datasets.ipynb`). Please download them from the links below and place them under your configured `DATA_ROOT` directory:

1. **CREMA-D**: [https://www.kaggle.com/datasets/ejlok1/cremad](https://www.kaggle.com/datasets/ejlok1/cremad)
2. **RAVDESS**: [https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio](https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio)
3. **TESS**: [https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess](https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess)
4. **SAVEE**: [https://www.kaggle.com/datasets/ejlok1/surrey-audiovisual-expressed-emotion-savee](https://www.kaggle.com/datasets/ejlok1/surrey-audiovisual-expressed-emotion-savee)
