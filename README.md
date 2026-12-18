# Catch Me If You Can: Mobile-Money Fraud

INF 321 Machine Learning, Final Project 3 (group project).

A mobile-money service can manually review only a small share of transactions. Every missed fraud loses its amount, and every review costs 500 units of analyst time. This project builds and evaluates models that decide which `TRANSFER` and `CASH_OUT` transactions to review, and checks what can be found without any fraud labels.

## Repository contents

| File | What it is |
|---|---|
| `Mobile_Money_Fraud.ipynb` | Full project notebook, Parts A–G: EDA, preprocessing, supervised models, cost-based threshold, evaluation and error analysis, Isolation Forest and k-means, three hypothesis tests, recommendations and limitations. |
| `Eda.ipynb` | Earlier teammate notebook covering Parts A–C (EDA, preprocessing, supervised models and cost comparison). It needs the PaySim CSV placed next to it. |
| `.gitignore` | Keeps the raw PaySim data and generated `data/` files out of the repo. |

## Data

**PaySim** is a synthetic mobile-money dataset (Lopez-Rojas, Elmir and Axelsson, 2016), available on [Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1). The full file has 6.3 million transactions, and fraud occurs only in `TRANSFER` and `CASH_OUT`.

No train/test files were provided for this project, so `Mobile_Money_Fraud.ipynb` builds its own split:

- keeps only `TRANSFER` and `CASH_OUT` rows;
- keeps all 8,213 frauds plus a random sample of 291,787 normal rows (fraud is about 2.7% of the sample);
- makes a stratified 80/20 split with seed 321: 240,000 labelled training rows and 60,000 unlabelled test rows with local IDs (`DEMO-000001`, …);
- uses six fields: `type`, `amount`, `oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`.

Inside the 240,000 training rows, identical records are kept together when splitting into development (about 70%), validation (15%) and an independent audit set (15%).

## How to run

**`Mobile_Money_Fraud.ipynb` is written for Google Colab.**

1. Open the notebook in Google Colab.
2. Choose Runtime → Run all. The data cell downloads PaySim (about 186 MB) and builds `data/train.csv` and `data/test_features.csv` itself. The full run may take several minutes because of model tuning.
3. The notebook writes `predictions.csv` (fraud scores for the 60,000 local test rows).

To run it locally, change the paths in the data cell from `/content/...` to local folders, and use Python 3.12 with pandas, NumPy, SciPy, scikit-learn and Matplotlib. Download the PaySim CSV yourself and adjust the read call, or keep the Colab download code.

All random seeds are fixed (`321`), so a rerun reproduces the same numbers.

## Method in brief

- **Metric:** average precision (PR-AUC). Accuracy is meaningless here, because always predicting "normal" is about 97% accurate and catches no fraud.
- **Preprocessing:** a leakage-safe `Pipeline` with median imputation, `log(1 + x)` scaling, standardisation and one-hot encoding. Three balance-gap features are built inside the pipeline: sender gap, recipient gap and drain gap (amount compared with the opening balance).
- **Models (3-fold CV, `GridSearchCV`):** a dummy baseline, logistic regression, decision tree and gradient boosting, plus a type-and-amount-only model to test how much the balance fields matter.
- **Money table:** the threshold that minimises total cost (500 per review plus missed fraud amounts) on the validation set, compared with reviewing nothing and a "review transfers above X" rule, and checked on the audit set.
- **Unsupervised:** Isolation Forest compared with the supervised model at the same 1% review budget, and k-means transaction profiles with a PCA map.
- **Hypothesis tests (Bonferroni, α = 0.05 / 3 ≈ 0.0167):** McNemar (supervised vs Isolation Forest), Mann–Whitney (fraud vs normal amounts), and a two-proportion z-test (zero ending balance).

## Main results

All figures are from the validation set unless noted.

| Item | Result |
|---|---|
| Selected model | Decision tree (development AP 0.9977 ± 0.0008) |
| Validation AP: tree / type + amount only | 0.995 / 0.317 |
| Tree at cost-minimising cutoff | 973 of 978 frauds found, 7 false alarms |
| Isolation Forest at a 1% queue (359 reviews) | 131 frauds found, versus 359 for the supervised model |
| H1 (McNemar) | Supervised model catches 228 more frauds, p < 0.0167 |
| H2 (Mann–Whitney) | Median fraud amount 440,203 vs 170,644 normal, p < 0.0167 |
| H3 (two proportions) | Zero ending balance: 97.96% of frauds vs 90.14% of normal, p < 0.0167 |

## Important caveats

- PaySim is simulated. The model relies almost entirely on `oldbalanceOrg` and `amount`, which looks like a simulator artifact. Performance would likely be lower on real bank data, and the balance fields may not be available before a payment is approved.
- The tree gives coarse, tied scores (hundreds of transactions share the top score), so results at a fixed 1% queue depend on how ties are broken.
- Fraud is about 2.7% of this sample but far rarer in the full data (about 0.3% of eligible transactions), so precision and savings would be lower in practice.
- The test rows have no labels held by an instructor, so `predictions.csv` is not an official submission file.

## Data source and licence

PaySim v2 by E. Lopez-Rojas, licensed CC BY-SA 4.0. The files generated by the notebook are filtered and sampled from it.