# DORA-SDG: Computational Framework for SDG Alignment Analysis in Banking Sustainability Reports

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![TÜBİTAK 2209/A](https://img.shields.io/badge/TÜBİTAK-2209%2FA%20Funded-red.svg)](https://www.tubitak.gov.tr/)
[![Platform: Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange.svg)](https://colab.research.google.com/)

> **A multi-method NLP pipeline for measuring Sustainable Development Goal (SDG) alignment in corporate banking sustainability reports — combining Sentence-BERT semantic similarity with TF-IDF cross-validation and bootstrap confidence intervals.**

---

## Overview

DORA-SDG is a reproducible, end-to-end text mining framework that maps banking sustainability report paragraphs to the UN's 17 Sustainable Development Goals using state-of-the-art sentence embedding models. Developed as part of a TÜBİTAK 2209/A funded research project comparing Turkish and French banking sectors (2015–2024).

**Key results from the study:**
- 15,679 SDG assignments across 9,290 paragraphs from 12 banks (6 Turkish, 6 French)
- Full coverage: all 17 SDGs represented in both countries
- SDG13 (Climate Action) achieved the highest mean semantic score (0.2611)
- Temporal analysis reveals a structural break at COVID-19 (2020: Δ = +0.0148)
- Cross-method agreement: Pearson r = 0.189, Spearman ρ = 0.159 (SBERT vs TF-IDF)

---

## Methodology

```
Annual/Sustainability Reports (TXT)
            │
            ▼
 ┌─────────────────────┐
 │  TextPreprocessor   │  Unicode normalisation, paragraph segmentation,
 │                     │  quality filtering (≥100 chars, ≥15 words, ≥40% alpha)
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │  SDGLexiconParser   │  Elsevier–2025 SDG Query Lexicon v2025
 │                     │  RegEx extraction, stopword filtering, term validation
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐     ┌─────────────────────┐
 │   SBERT Encoder     │     │   TF-IDF Vectoriser  │
 │  all-MiniLM-L6-v2   │     │  unigram + bigram    │
 │  384-dim embeddings │     │  fit-once, transform │
 │  (pre-cached x17)   │     │  (pre-cached x17)    │
 └──────────┬──────────┘     └──────────┬──────────┘
            │                           │
            └───────────┬───────────────┘
                        │  cosine similarity
                        ▼
            ┌─────────────────────┐
            │     SDG Mapper      │  Adaptive threshold: μ + 0.5σ
            │                     │  Top-K=2 assignments per paragraph
            │                     │  Confidence: margin-based score
            └──────────┬──────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │ StatisticalAnalyser │  Bootstrap CI (B=1,000)
            │                     │  Cross-method agreement (Pearson r, Spearman ρ)
            │                     │  Group-level descriptive statistics
            └──────────┬──────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │ VisualisationEngine │  8 publication-quality figures
            │                     │  Colour-blind safe palette (Okabe-Ito)
            │                     │  300 DPI, matplotlib + seaborn
            └─────────────────────┘
```

---

## Repository Structure

```
dora-sdg/
├── sdg_project_v2.py          # Main pipeline (1,416 lines, fully documented)
├── README.md                  # This file
├── LICENSE                    # CC BY-NC 4.0
├── CITATION.cff               # Academic citation metadata
├── requirements.txt           # Python dependencies
├── .gitignore                 # Standard Python gitignore
└── docs/
    └── methodology_notes.md   # Extended methodology documentation
```

---

## Quick Start (Google Colab)

```python
# 1. Mount Google Drive
from google.colab import drive
drive.mount('/content/drive')

# 2. Set your paths in the Config class (top of script)
# text_dir  = '/content/drive/MyDrive/YOUR_PATH/text_reports'
# dict_dir  = '/content/drive/MyDrive/YOUR_PATH/dictionary'
# output_dir= '/content/drive/MyDrive/YOUR_PATH/output'

# 3. Run the full pipeline
pipeline = AnalysisPipeline(cfg=CFG)
result   = pipeline.run()
```

**Expected runtime:** ~25–45 minutes for 12 banks × 10 years on Colab free tier (T4 GPU not required).

---

## Data Requirements

### Text Reports
Place annual/sustainability reports as `.txt` files in `text_dir`:
```
text_reports/
├── akbank2015.txt
├── akbank2016.txt
├── bnpparibas2015.txt
└── ...
```

**Filename convention:** `{bankname}{year}.txt`  
Bank name must match one of the keys in `BANK_DATABASE` (see script).

### SDG Lexicon
Place Elsevier–2025 SDG Query Lexicon files in `dict_dir`:
```
dictionary/
├── SDG01.txt
├── SDG02.txt
├── ...
└── SDG17.txt
```

**Source:** [Elsevier SDG Query Lexicon v2025 — Mendeley Data](https://data.mendeley.com/datasets/y2zyy9vwze/1)

---

## Configuration

All parameters are centralised in the `Config` dataclass at the top of the script:

```python
@dataclass
class Config:
    # Paths
    text_dir        : str   = "/content/drive/MyDrive/..."
    dict_dir        : str   = "/content/drive/MyDrive/..."
    output_dir      : str   = "/content/drive/MyDrive/..."

    # Model
    sbert_model     : str   = "all-MiniLM-L6-v2"
    sbert_max_terms : int   = 150

    # Mapping thresholds
    min_similarity  : float = 0.10
    selection_sigma : float = 0.50    # μ + k·σ adaptive threshold
    top_k_sdgs      : int   = 2

    # Statistics
    bootstrap_n     : int   = 1000
    random_seed     : int   = 42

    # Output
    fig_dpi         : int   = 300
    fig_format      : str   = "png"   # or "pdf" for camera-ready
```

---

## Output Files

| File | Description |
|------|-------------|
| `results/dora_sdg_analysis_{timestamp}.xlsx` | 7-sheet Excel workbook (15,679 records) |
| `figures/fig01_bank_performance.png` | 4-panel bank-level comparison |
| `figures/fig02_sdg_engagement.png` | SDG-level engagement analysis |
| `figures/fig03_country_comparison.png` | Country comparison + heatmap |
| `figures/fig04_bank_sdg_heatmap.png` | Bank × SDG alignment matrix |
| `figures/fig05_temporal_trends.png` | 2015–2024 temporal evolution |
| `figures/fig06_yearly_bank_trends.png` | Per-bank yearly trend grid |
| `figures/fig07_sdg_temporal_grid.png` | Per-SDG temporal grid |
| `figures/fig08_cross_method_agreement.png` | SBERT vs TF-IDF scatter |
| `logs/dora_sdg_{timestamp}.log` | Full execution log |

---

## Technical Notes

**Why SBERT over keyword matching?**  
Sustainability reporting language uses conceptual framing, metaphors, and high-level narrative structures rather than direct keywords. SBERT's contextual embeddings capture this semantic layer that TF-IDF misses — evidenced by the low cross-method correlation (r = 0.189), which reflects different analytical layers rather than methodological weakness.

**Performance optimisation:**  
SDG embeddings are pre-computed once at initialisation (17 vectors), eliminating redundant inference across 15,000+ paragraph-SDG pairs. Same principle applied to TF-IDF: vectoriser is fit once on SDG texts, paragraphs are transformed (not re-fit).

**Adaptive thresholding (μ + 0.5σ):**  
Rather than a fixed similarity cutoff, each paragraph's top SDGs are selected relative to its own score distribution. This reduces systematic bias introduced by paragraphs with globally high or low similarity profiles.

---

## Citation

If you use this framework in your research, please cite:

```bibtex
@software{ozdemir2025dorasdg,
  author    = {Özdemir, Cem Dora},
  title     = {DORA-SDG: A Computational Framework for SDG Alignment
               Analysis in Banking Sustainability Reports},
  year      = {2025},
  publisher = {GitHub},
  url       = {https://github.com/cemdora/dora-sdg},
  note      = {TÜBİTAK 2209/A Funded Research Project,
               Ege University}
}
```

For the associated research report:

> Özdemir, C. D. (2025). *Sürdürülebilir Bankacılık Uygulamalarının Sürdürülebilir Kalkınma Amaçları Çerçevesinde Karşılaştırılması: Türkiye ve Fransa Örneği* [TÜBİTAK 2209/A Sonuç Raporu]. Ege Üniversitesi.

---

## Author

**Cem Dora Özdemir**  
MSc Business Administration (Thesis Track) — Ege University, İzmir  
BSc Business Administration — Ege University  
Erasmus+ — Université de Strasbourg, France  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-cemdora-blue)](https://linkedin.com/in/cemdora)
[![Email](https://img.shields.io/badge/Email-ozdemircemdora%40gmail.com-red)](mailto:ozdemircemdora@gmail.com)

**Supervisor:** Prof. Dr. Dilek Demirhan  
Dean, Faculty of Economics & Administrative Sciences — Ege University

---

## License

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to use, adapt, and build upon this work for **non-commercial, academic purposes**, provided you give appropriate credit to the original author. Commercial use is not permitted without explicit written permission.

© 2025 Cem Dora Özdemir
