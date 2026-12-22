# HGSOC-Oxygen-Survival-ML

Code and results for:

> Sukkuea, A.; Kimseng, R.; Rattanapan, Y. *Tumour Hypoxia, Oxidative Stress and Genomic Instability as Survival Predictors in High-Grade Serous Ovarian Cancer: A Leakage-Audited Explainable Machine-Learning Study.* *Oxygen* (MDPI), manuscript oxygen-4728000, revised version (Revision 1).
>
> Correspondence: Yanisa Rattanapan (yanisa.rt@wu.ac.th)

The study asks whether somatic genomic data and transcriptomic oxygen-biology programmes (hypoxia, reactive oxygen species, oxidative phosphorylation, glycolysis) improve overall-survival prediction beyond age, grade and FIGO stage in high-grade serous ovarian cancer, when every data-dependent step is fitted inside the training folds.

## Contents

| Path | What it does |
|---|---|
| `notebooks/01_genomic_survival_leakage_audit.ipynb` | Part 1 (n = 395): clinical vs clinical + mutation / pathway-HRD / genome-instability features; ridge and elastic-net Cox, random survival forest, XGBoost-Cox, DeepSurv; 10 × 5-fold CV; corrected resampled t-test; leakage audit; TreeSHAP and SHAP-space subtypes; calibration, decision curves, platinum resistance, ancestry subgroups. |
| `notebooks/02_oxygen_biology_hypoxia_ros.ipynb` | Part 2 (n = 292): Buffa/Winter/Ragnum hypoxia scores and MSigDB Hallmark hypoxia, ROS, OXPHOS and glycolysis programmes; adjusted Cox models; incremental value with minimum detectable effect; transcriptome-wide leakage dose–response with a permutation null; correlations with genome instability. |
| `notebooks/03_revision_analyses.ipynb` | Part 3, added in revision: residual disease as a covariate; integrated Brier score (6–60 months) as the primary metric; 30 repeats and 10-fold sensitivity; nested tuning; patient-level bootstrap; Riley sample-size criteria; platinum-free interval as a time-to-event endpoint; SHAP-cluster stability with a permutation null; purity, stromal and immune adjustment; LASSO Cox leakage audit; external validation in GSE32062 and GSE140082 (ICON7); smooth calibration, decision curves and continuous risk score; all revised figures. |
| `results/part1`, `results/part2` | Tables (CSV) and figures (PNG) produced by notebooks 01 and 02. |
| `results/part3` | Tables (CSV) and intermediate results produced by notebook 03. |
| `figures/` | Figures of the first submission and its graphical abstract. |
| `figures/revision/` | Figures 1–12, Figure S1 and the graphical abstract of the revised manuscript (PNG, 700 dpi). |

## Data

All data are public and are downloaded or uploaded inside the notebooks:

* cBioPortal study `ov_tcga_pan_can_atlas_2018` (clinical, MC3 mutations, GISTIC copy number, arm-level CNA, RNA-seq RSEM, hypoxia scores, treatment timeline) — <https://www.cbioportal.org/study/summary?id=ov_tcga_pan_can_atlas_2018>
* FIGO stage from the legacy TCGA OV study (`ov_tcga`) via the cBioPortal API, with the TCGA Pan-Cancer Clinical Data Resource (TCGA-CDR) as fallback.
* MSigDB Hallmark gene sets v2023.2.Hs (via `gseapy`); notebook 03 reads the Hallmark sets from msigdbr 7.5.1.
* Residual disease from the TCGA OV 2011 study (`ov_tcga_pub`) via the cBioPortal API.
* Tumour purity (CPE, ABSOLUTE) from the TCGAbiolinks package; ESTIMATE stromal and immune gene sets.
* GEO series GSE32062 (GPL6480) and GSE140082 (GPL10558, ICON7 trial) for external validation.

No individual-level data are redistributed in this repository.

## How to run

1. Open a notebook in Google Colab (GPU not required; a T4 runtime shortens DeepSurv).
2. Run all cells. The first cell installs the dependencies (`requirements.txt`).
3. If the cBioPortal download is blocked, put `ov_tcga_pan_can_atlas_2018.tar.gz` in Google Drive or upload it when prompted.
4. Results are written to `/content/ov_results` (Part 1), `/content/ov_results_part2` (Part 2) and `/content/ov_results_revision` (Part 3) and zipped for download.
5. Notebook 03 downloads all its data itself and takes about 3–4 h on a two-core CPU runtime; finished jobs are saved and skipped on a rerun. It needs the outputs `table_leakage_audit.csv` and `leakage_audit_highdim.csv` of notebooks 01 and 02, which it fetches from `results/` in this repository.

Random seeds are fixed; the repository results were produced with the settings in the notebooks (`N_REPEATS = 10`, `N_FOLDS = 5`; notebook 03 also runs 30 repeats and 10 folds as sensitivity analyses).

## Citation

Please cite the article once published.

## License

Code: MIT License. Data remain under the terms of their original providers (TCGA, cBioPortal, MSigDB).
