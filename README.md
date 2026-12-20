# Intrusion Detection on CIC-IDS2017: MLP vs Classical Models

Binary network-intrusion detection (attack vs benign) on the full
[CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) dataset
(2.83 M flows, 15 attack types).  
Four models are compared — Logistic Regression, Random Forest,
HistGradientBoosting and a residual MLP — under a strict
**FPR &le; 1 %** operating constraint, with regime-shift stress tests
that hold out entire days or attack families.

## Key Highlights

| Step | What was done |
|------|---------------|
| **Data audit** | Removed 630,960 exact-duplicate flows, 8 constant columns, 7 identical-column pairs; imputed NaN/Inf in rate features |
| **Leakage prevention** | Dropped all 6 identifier columns; `StratifiedGroupKFold` on `day:minute` groups; session-chain purge across splits (51,403 flows removed) |
| **Day-fingerprint test** | Benign Monday-vs-other classifier reaches ROC AUC 0.758, confirming capture-condition leakage that IP/port removal alone does not fix |
| **Threshold rule** | Highest Validation recall at Validation FPR &le; 1 %, locked for Test |
| **Stress test 1** | Unseen day (all Friday traffic) &mdash; best PR-AUC drops to 0.880 (HistGB) |
| **Stress test 2** | Unseen attack family (5 DoS classes removed from training) &mdash; best PR-AUC 0.836 (HistGB) |

## Test-Set Results (mean &plusmn; std over 3 seeds)

| Model | PR-AUC | Precision | Recall | Macro F1 | FPR | Train (s) | ms / 1 k flows |
|-------|--------|-----------|--------|----------|-----|-----------|-----------------|
| **HistGradientBoosting** | **0.9966** | **0.8101** | 0.9919 | **0.9437** | 0.84 % | 35.5 | 17.4 |
| Random Forest | 0.9948 &plusmn; 0.0005 | 0.7934 &plusmn; 0.0040 | **0.9935 &plusmn; 0.0011** | 0.9387 &plusmn; 0.0011 | 0.94 % | 45.5 &plusmn; 1.1 | 4.6 &plusmn; 0.03 |
| MLP (42 113 params) | 0.9889 &plusmn; 0.0018 | 0.8058 &plusmn; 0.0032 | 0.9809 &plusmn; 0.0028 | 0.9400 &plusmn; 0.0015 | 0.86 % | 203.4 &plusmn; 9.1 | 3.5 &plusmn; 0.9 |
| Logistic Regression | 0.7889 | 0.7273 | 0.7217 | 0.8573 | 0.98 % | 46.6 | 0.3 |

> Test attack prevalence: 3.5 %. All models respect the 1 % FPR budget.

### Confusion matrices (seed 42)

![Confusion matrices](figs/confusion.png)

### MLP learning curves

![Learning curves](figs/learning_curves.png)

### Threshold sweep (MLP, Validation)

![Threshold sweep](figs/threshold_sweep.png)

## Repository Structure

```
.
├── Assignment1_CICIDS2017.ipynb   # full notebook (code + outputs + plots)
├── requirements.txt               # pip dependencies
├── .gitignore
├── figs/
│   ├── confusion.png              # confusion matrices for all 4 models
│   ├── learning_curves.png        # MLP train/val loss and PR-AUC
│   ├── threshold_sweep.png        # precision/recall/FPR vs threshold
│   └── results_all_runs.csv       # per-seed test metrics
└── src/
    └── notebook_source.py         # .py mirror of the notebook
```

## How to Run

```bash
# 1. Clone
git clone https://github.com/<your-username>/cic-ids2017-intrusion-detection.git
cd cic-ids2017-intrusion-detection

# 2. Create a virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Get the data
#    Download "GeneratedLabelledFlows.zip" from the CIC-IDS2017 page
#    and EITHER:
#      a) place the zip in the repo root (the notebook will unzip it), OR
#      b) extract the 8 CSV files directly into data/cic/

# 5. Run
jupyter notebook Assignment1_CICIDS2017.ipynb
#    Run All — first run trains everything (~25-30 min on 1 CPU core,
#    ~3 GB RAM) and caches models in cache/.
```

## References

- Sharafaldin I., Habibi Lashkari A., Ghorbani A. A. *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP 2018.
- Engelen G., Rimmer V., Joosen W. *Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study.* IEEE S&P Workshops 2021.
