# pico-JEPA: Understanding Video with Ultra-Lightweight Models and Collective Wisdom

LaTeX manuscript, bibliography, and figures for **pico-JEPA**, an ultra-lightweight adaptation of Joint Embedding Predictive Architecture (JEPA) / V-JEPA designed for resource-constrained hardware and ensemble voting.

> **Codebase:** Looking for the implementation? See [BHI-Research/pico-jepa](https://github.com/BHI-Research/pico-jepa).

## Overview

Training large video foundation models typically requires GPU clusters and massive compute budgets. **pico-JEPA** explores strategic miniaturization so multiple lightweight models (trained on data subsets or distinct configurations) can collaborate via majority voting for video action classification.

- **Core architecture:** Vision Transformer (ViT) online encoder with spatio-temporal masking, EMA-updated target encoder, and a lightweight Transformer predictor, trained with AdamW, cosine annealing with warmup, and gradient clipping.
- **Hardware used in experiments:** Intel i7 CPU, 64 GB RAM, and 2x NVIDIA GTX 1060 (6 GB VRAM each), with CPU-friendly execution in mind.
- **Benchmark:** Subset evaluation on **Kinetics-700** (4-class comparison).

## Highlights (Kinetics-700, 4-Class Mean Accuracy)

| Model / Strategy | Mean Accuracy |
| :--- | :---: |
| General (full training split) | 57.15% |
| Partial 1 | 53.44% |
| Partial 2 | 50.42% |
| Partial 3 | 55.08% |
| Partial 4 | 53.54% |
| **Majority Voting (1 to 4)** | **57.63%** |

## Repository Contents

- `main.tex` & `references.bib`: Manuscript source and bibliography (LNCS format via `llncs.cls` and `splncs03.bst`).
- `figures/`: Architecture and analysis assets (`pico_jepa.png`, `patches.png`, `patch_embeddings_Thin.png`).
- `paper.pdf`: Compiled PDF version of the manuscript.

## Authors

Adrián Rostagno, Javier Iparraguirre, Guillermo Friedrich, Santiago Aggio, Roberto Briatore, Lucas Tobio, and Diego Coca  
*Universidad Tecnológica Nacional, Facultad Regional Bahía Blanca (UTN FRBB)*

## Citation (Draft)

```bibtex
@unpublished{rostagno_pico_jepa,
  title   = {pico-JEPA: Comprendiendo el Video con Modelos Ultra-Ligeros y la Sabidur{\'\i}a Colectiva},
  author  = {Rostagno, Adri{\'a}n and Iparraguirre, Javier and Friedrich, Guillermo and Aggio, Santiago and Briatore, Roberto and Tobio, Lucas and Coca, Diego},
  note    = {Manuscript, UTN FRBB}
}
