# Catch Me If You Can — Mobile-Money Fraud

INF 321 final project on fraud detection in simulated mobile-money transactions.

- [Eda.ipynb](Eda.ipynb) contains Parts A–G and the prediction export.
- [Fraud_Slides.pptx](Fraud_Slides.pptx) is the editable presentation. [Fraud_Slides.pdf](Fraud_Slides.pdf) is the submission copy.
- [predictions.csv](predictions.csv) contains the scores for the local PaySim holdout.

## Run the notebook

1. Download and extract [PaySim from Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1).
2. Place `PS_20174392719_1491204439457_log.csv` next to the notebook.
3. Open the notebook in Jupyter or VS Code. Use Python with NumPy, pandas, Matplotlib, scikit-learn and SciPy. Run the notebook from top to bottom.

## Prediction file

The current run uses the Kaggle TRANSFER and CASH_OUT rows. We keep 60% for training, 20% for validation and 20% as a local test. The file has 554,082 rows with `id` and `prediction` columns. Here, `id` is the 1-based data-row number in the original Kaggle CSV.

For a Moodle submission, put the course training CSV and test features CSV next to the notebook and rerun it. With the official test file present, the export takes the IDs directly from that file.
