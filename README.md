# HGSOC-Oxygen-Survival-ML

Code and results for:

> Sukkuea, A.; Kimseng, R.; Rattanapan, Y. *Tumour Hypoxia, Oxidative Stress and Genomic Instability as Survival Predictors in High-Grade Serous Ovarian Cancer: A Leakage-Audited Explainable Machine-Learning Study.* Submitted to *Oxygen* (MDPI).
>
> Correspondence: Yanisa Rattanapan (yanisa.rt@wu.ac.th)

The study asks whether somatic genomic data and transcriptomic oxygen-biology programmes (hypoxia, reactive oxygen species, oxidative phosphorylation, glycolysis) improve overall-survival prediction beyond age, grade and FIGO stage in high-grade serous ovarian cancer, when every data-dependent step is fitted inside the training folds.

## Contents

| Path | What it does |
|---|---|
| `notebooks/01_genomic_survival_leakage_audit.ipynb` | Part 1 (n = 395): clinical vs clinical + mutation / pathway-HRD / genome-instability features; ridge and elastic-net Cox, random survival forest, XGBoost-Cox, DeepSurv; 10 × 5-fold CV; corrected resampled t-test; leakage audit; TreeSHAP and SHAP-space subtypes; calibration, decision curves, platinum resistance, ancestry subgroups. |
| `notebooks/02_oxygen_biology_hypoxia_ros.ipynb` | Part 2 (n = 292): Buffa/Winter/Ragnum hypoxia scores and MSigDB Hallmark hypoxia, ROS, OXPHOS and glycolysis programmes; adjusted Cox models; incremental value with minimum detectable effect; transcriptome-wide leakage dose–response with a permutation null; correlations with genome instability. |
| `results/part1`, `results/part2` | Tables (CSV) and figures (PNG) produced by the notebooks for the manuscript. |
| `figures/` | Manuscript Figures 1–11 (PNG; vector PDF where available) and the graphical abstract. |

## Data

All data are public and are downloaded or uploaded inside the notebooks:

* cBioPortal study `ov_tcga_pan_can_atlas_2018` (clinical, MC3 mutations, GISTIC copy number, arm-level CNA, RNA-seq RSEM, hypoxia scores, treatment timeline) — <https://www.cbioportal.org/study/summary?id=ov_tcga_pan_can_atlas_2018>
* FIGO stage from the legacy TCGA OV study (`ov_tcga`) via the cBioPortal API, with the TCGA Pan-Cancer Clinical Data Resource (TCGA-CDR) as fallback.
* MSigDB Hallmark gene sets v2023.2.Hs (via `gseapy`).

No individual-level data are redistributed in this repository.

## How to run

1. Open a notebook in Google Colab (GPU not required; a T4 runtime shortens DeepSurv).
2. Run all cells. The first cell installs the dependencies (`requirements.txt`).
3. If the cBioPortal download is blocked, put `ov_tcga_pan_can_atlas_2018.tar.gz` in Google Drive or upload it when prompted.
4. Results are written to `/content/ov_results` (Part 1) and `/content/ov_results_part2` (Part 2) and zipped for download.

Random seeds are fixed; the repository results were produced with the settings in the notebooks (`N_REPEATS = 10`, `N_FOLDS = 5`).

## Citation

See `CITATION.cff`. Please cite the article once published.

## License

Code: MIT License (see `LICENSE`). Data remain under the terms of their original providers (TCGA, cBioPortal, MSigDB).
