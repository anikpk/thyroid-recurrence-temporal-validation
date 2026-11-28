# A Temporally Valid and Clinically Calibrated Machine Learning Framework for Thyroid Cancer Recurrence Prediction

Code for the paper accepted at the **2026 29th International Conference on Computer and Information Technology (IEEE ICCIT 2026)**, 18–20 December 2026, Cox's Bazar, Bangladesh.

**Authors:** Anik Pramanik, Arpita Saha, MD Imdadul Haque, Md. Sadekur Rahman, Md Ashraful Alam

---

## Overview

Machine learning models for recurrence prediction in differentiated thyroid cancer (DTC) report near-perfect discrimination on the public 383-patient UCI cohort, but they use predictors that are only observed **after** treatment. This repository implements a temporally valid and clinically calibrated evaluation framework:

- **Duplicate audit:** 19 exact duplicate records removed (n = 364, 108 recurrences).
- **Temporal feature tiering:** predictors assigned to the clinical decision point at which they become available:

  | Tier | Added predictors | # features |
  |---|---|---|
  | T0 (pre-operative) | Age, gender, smoking, smoking history, radiotherapy history, thyroid function, physical examination, adenopathy | 8 |
  | T1 (post-surgical) | + pathology, focality, T, N, M, stage | 14 |
  | T1+R (diagnosis-time limit) | + ATA initial risk | 15 |
  | T2 (post-therapy) | + response to initial therapy | 16 |

- **Replication audit** of the original single-split design (283/100) over 200 random seeds, with ablations of ATA risk and response to therapy.
- **Repeated nested cross-validation** (10 × 5 outer, 5-fold inner) for L2-logistic regression, RBF-SVM, random forest, and XGBoost.
- **In-fold calibration** (Platt scaling and isotonic regression).
- **Guideline benchmarking** against ATA initial risk and ATA response-to-therapy categories (paired ΔAUC with bootstrap CIs, fast DeLong test, categorical NRI, within-risk-category AUC).
- **Clinical utility and explainability:** decision curve analysis and grouped TreeSHAP.

## Key results

| Finding | Value |
|---|---|
| RF AUC, original design, all features | 0.987 |
| RF AUC, original design, without response to therapy | 0.929 |
| Diagnosis-time (T1+R) nested-CV AUC, RF | 0.925 |
| ΔAUC vs. ATA initial risk | +0.033 (95% CI 0.013–0.051), p = 0.002 |
| AUC within ATA intermediate-risk patients | 0.74–0.76 |
| Post-therapy ML vs. response to therapy alone | ΔAUC +0.006, p = 0.371 |
| ECE, RF (uncalibrated → Platt) | 0.058 → 0.038 |

See the paper for full details.

## Repository structure

```
.
├── notebooks/
│   └── thyroid_recurrence_analysis.ipynb   # full analysis pipeline
├── data/
│   ├── README.md                           # how to obtain the dataset
│   └── download_data.py                    # downloads the UCI dataset
├── figures/                                # generated figures
├── results/                                # generated tables / metrics
├── requirements.txt
├── CITATION.cff
├── LICENSE
└── README.md
```

## Setup

```bash
git clone https://github.com/YOUR-USERNAME/thyroid-recurrence-temporal-validation.git
cd thyroid-recurrence-temporal-validation
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Data

The study uses the public **Differentiated Thyroid Cancer Recurrence** dataset (UCI Machine Learning Repository, ID 915, DOI: [10.24432/C5632J](https://doi.org/10.24432/C5632J)). The data are not redistributed here. Download them with:

```bash
python data/download_data.py
```

This saves `data/Thyroid_Diff.csv`. See [`data/README.md`](data/README.md) for details.

## Reproducing the results

```bash
jupyter notebook notebooks/thyroid_recurrence_analysis.ipynb
```

Run all cells in order. The random seed is fixed at 42. Repeated nested cross-validation and the 200-seed replication audit take some time on a CPU; a Kaggle or Colab notebook also works.

## Citation

If you use this code, please cite:

```bibtex
@inproceedings{pramanik2026thyroid,
  author    = {Pramanik, Anik and Saha, Arpita and Haque, MD Imdadul and Rahman, Md. Sadekur and Alam, Md Ashraful},
  title     = {A Temporally Valid and Clinically Calibrated Machine Learning Framework for Thyroid Cancer Recurrence Prediction},
  booktitle = {Proc. 29th Int. Conf. Computer and Information Technology (ICCIT)},
  address   = {Cox's Bazar, Bangladesh},
  year      = {2026}
}
```

Please also cite the original dataset:

> S. Borzooei, G. Briganti, M. Golparian, J. R. Lechien, and A. Tarokhian, "Machine learning for risk stratification of thyroid cancer patients: a 15-year cohort study," *European Archives of Oto-Rhino-Laryngology*, vol. 281, no. 4, pp. 2095–2104, 2024.

## License

This code is released under the [MIT License](LICENSE). The dataset is subject to the terms of the UCI Machine Learning Repository.

## Disclaimer

This code is for research purposes only and is not intended for clinical decision-making.
