# Prevalence shift and pseudo-labeling for rare findings in multi-label chest X-ray

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677790.svg)](https://doi.org/10.5281/zenodo.25677790)

Code and aggregated results for the paper

> B. S. Negara, *How Prevalence Shift Breaks Pseudo-Labeling for Rare Findings in Multi-Label Chest X-Ray: A Comparative Analysis of Thresholding and Prior Strategies* (under review).

The study asks how fragile published pseudo-label selection rules are when the prevalence of the unlabeled pool differs from that of the labeled set, with a focus on seven rare CheXpert findings. Only published methods are compared: a global FixMatch threshold, distribution alignment (Ihler et al., 2024), a one-step FlexMatch-style per-class threshold, and CAP-style quotas with the labeled prior, an EM-estimated prior (Saerens et al., 2002), a BBSE/ACC-estimated prior (Lipton et al., 2018), and the oracle prior.

## Contents

| Path | Description |
|---|---|
| `notebooks/E16_offline_analysis.ipynb` | Kaggle notebook: trains six supervised DenseNet-121 models (5% and 20% labeled, three seeds), predicts the unlabeled pool once, and applies all selection rules under no shift, rare-up and rare-down. |
| `results/E16/` | Aggregated outputs: per-rule metrics (`E16_long.csv`), estimated priors (`E16_prior.csv`), rare-finding PL F1 table, decision-rule summary (`E16_ringkasan.txt`), figure and configuration. |

## Data

CheXpert-v1.0-small must be obtained from the Stanford AIMI Center under its licence; no images or labels are redistributed here. The notebook expects the Kaggle copy of CheXpert-v1.0-small and a file `split_and_prior.npz` with the patient-level split indices (`idx_lab`, `idx_unl`, `idx_test`) into the frontal training images. The split file is provided in `splits/split_and_prior.npz`; it contains only image indices (`idx_lab` 17,509, `idx_unl` 154,312, `idx_test` 19,206, by patient) into the frontal images of CheXpert-v1.0-small `train.csv` in file order, and the aggregate per-finding prevalence of each part. Upload this folder as a Kaggle dataset and add it as an input.

## Running

1. Create a Kaggle notebook from `notebooks/E16_offline_analysis.ipynb` (GPU T4, Internet on).
2. Add CheXpert-v1.0-small and a folder containing `split_and_prior.npz` as inputs.
3. Run cells 1–8 (cell 8 is a quick smoke test), then *Save Version → Save & Run All*.
4. Download `E16_results.zip` from the notebook output.

One run takes about 4–5 hours on one T4 GPU. Code comments are partly in Indonesian.

## Licence

Code: MIT (see `LICENSE`). Results are derived from CheXpert and are subject to its terms.
