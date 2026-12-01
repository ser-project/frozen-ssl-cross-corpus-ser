# Efficient Layer Selection and Downstream Architecture Comparison for Frozen SSL-Based Cross-Corpus Speech Emotion Recognition

Official code repository for the manuscript "Efficient Layer Selection and Downstream Architecture Comparison for Frozen SSL-Based Cross-Corpus Speech Emotion Recognition".

## Overview

This repository provides the experimental pipeline for cross-corpus Speech Emotion Recognition (SER) using frozen Self-Supervised Learning (SSL) speech representations (WavLM, HuBERT, and wav2vec 2.0). The codebase covers standardized preprocessing across four benchmark datasets, speaker-disjoint cross-corpus evaluation splits (`CC2`, `CC3`, `CC4`), systematic evaluation of downstream classifier architectures, layer-wise representation analysis, statistical significance testing, and computational efficiency benchmarking.

## Repository Structure

```text
├── data/
│   └── README.md                       # Notes on data handling
├── notebooks/
│   ├── 00_data_preparation/            # Dataset download, 16 kHz resampling, duration analysis, preprocessing & split construction
│   ├── 01_feature_extraction/          # Frozen SSL feature extraction (WavLM, HuBERT, wav2vec 2.0)
│   ├── 02_stage1_encoders/             # Stage 1: Comparison of frozen SSL backbones (H0 baseline)
│   ├── 03_stage2_architectures/        # Stage 2: Downstream architecture evaluation (H1 & H2)
│   ├── 04_stage3_layers/               # Stage 3: Layer-wise performance & statistical analysis
│   ├── 05_layer6_vs_weightedsum/       # Direct comparison between Layer 6 and learnable weighted sum
│   └── 06_analysis/                    # Probes, t-SNE/UMAP, statistical tests, efficiency & baseline benchmarks
├── CITATION.cff                        # Citation metadata
├── LICENSE                             # MIT License
└── requirements.txt                    # Python package dependencies
```

## Datasets

Due to dataset licensing restrictions, raw audio files are not distributed in this repository. The four corpora are publicly available from their original sources:

1. **CREMA-D**: https://github.com/CheyneyComputerScience/CREMA-D
2. **RAVDESS**: https://doi.org/10.5281/zenodo.1188976
3. **TESS**: https://doi.org/10.5683/SP2/E8H2MF
4. **SAVEE**: https://cvssp.org/savee/

For convenience, the copies used in this study were retrieved from public Kaggle mirrors via `kagglehub` (see `notebooks/00_data_preparation/Datasetleri indirme kodu.ipynb`):

- CREMA-D: https://www.kaggle.com/datasets/ejlok1/cremad
- RAVDESS: https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio
- TESS: https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess
- SAVEE: https://www.kaggle.com/datasets/ejlok1/surrey-audiovisual-expressed-emotion-savee

## Usage

The notebooks were developed and run on Google Colab with data stored on Google Drive. Before running them, update the Drive paths (e.g. `/content/drive/MyDrive/SER_DATASETS`) to match your own storage location, and install the dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks in the order of their folder numbers (`00` → `06`).
