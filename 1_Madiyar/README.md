# DLC Assignment 1: Leakage-Free Intrusion Detection on CIC-IDS2017

**Course:** Deep Learning in Cybersecurity (DLC), Astana IT University, 2026–2027
**Team:** Amirkhanov Madiyar, Kabidenov Eldar
**Project topic:** *Evaluating the Generalization of Deep Learning Intrusion Detection Models to Unseen Attacks under Temporal Distribution Shift*

## What is in this repository

| Path | Content |
|---|---|
| `A1_CICIDS2017_leakage_free_IDS.ipynb` | Full pipeline with outputs: Part A (EDA, leakage audit, split), B (baselines), C (PyTorch MLP), D (multi-seed, shift, error analysis) |
| `results/` | Every table produced by the notebook, as CSV (class counts, feature audit, split distribution, tuning grids, test/shift tables, per-class recall) and `summary.json` |
| `figures/` | Split distribution, learning curves, threshold sweep, confusion matrices, shift recall |
| `report/` | Final report (PDF) |
| `requirements.txt` | Python packages |

## How to reproduce

1. Download `GeneratedLabelledFlows.zip` (folder **CSVs**) from https://www.unb.ca/cic/datasets/ids-2017.html and unzip it
   next to the notebook, so the CSVs are in `GeneratedLabelledFlows/TrafficLabelling_/`.
   The `MachineLearningCSV` version **cannot** be used: it has no `Timestamp` / `Flow ID`, which the chronological split needs.
   You can also point the notebook elsewhere with the environment variable `CIC_DIR`.
2. `pip install -r requirements.txt` (Python 3.10+).
3. Run the notebook top to bottom. On 2 CPU cores the whole run took about 40 minutes. The data is not in the repository (≈1.2 GB, see `.gitignore`).

Settings at the top of the notebook: `BENIGN_FRAC = 0.40` (documented subset, see below), `SEEDS = [42, 1024, 2026]`,
`HELD_OUT = "PortScan"`, `MAX_FPR = 0.01`. A CUDA GPU is used automatically if available.

## Key design decisions

* **Task:** binary, BENIGN vs ATTACK. Attack types are kept for the analysis only.
* **Cleaning:** removed 288,602 empty rows (Thursday WebAttacks file), 630,960 duplicate flow vectors (keeping the earliest copy, *before* splitting) and 622 conflicting vectors (same features, different label). `±Inf` was set to NaN and imputed with the Train median.
* **Dropped features:** identifiers (`Flow ID`, IPs, ports, `Timestamp`), 8 constant columns, 4 near-constant flag columns, and the duplicated column `Fwd Header Length.1`. 65 features remain. Full list with reasons: `results/A_feature_audit.csv`.
* **Split:** inside every (capture file × label) stratum, the data is cut chronologically into 70/15/15 at whole-minute boundaries. The group key is (file, label, minute). Zero key overlap and correct temporal order are checked with `assert`s in the notebook. `Flow ID` is **not** usable as a session key, because attack tools reuse source ports (DoS Hulk: 172k flows, 14k Flow IDs).
* **Shift slice:** the entire Friday PortScan capture is held out and never used for training, tuning or thresholding.
* **Subset:** all attack flows plus a fixed-seed 40% sample of BENIGN flows. This is because of the compute limit (2 CPU cores, about 8 GB RAM, no GPU).
* **Preprocessing:** signed `log1p`, then a median imputer and `RobustScaler`, both fitted on Train only.
* **Threshold:** for every model, the threshold is chosen on Validation as the highest recall with FPR ≤ 1%, then frozen for Test and Shift.

## AI use disclosure

Generative AI (Claude, Anthropic) was used to help write the pipeline code and the first draft of the documentation and report.
All design decisions, results and code were reviewed and verified by the team. Every member can explain their own part.
