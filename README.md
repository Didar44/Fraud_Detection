# Catch Me If You Can — Mobile-Money Fraud

This is an INF 321 group project on detecting fraud in simulated mobile-money transactions. `Eda.ipynb` contains Parts A–C, including exploratory analysis, preprocessing, and the supervised model and cost comparison. The team will continue with Parts D–G.

## Run the notebook

1. Download and extract [PaySim from Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1).
2. Put `PS_20174392719_1491204439457_log.csv` next to `Eda.ipynb`.
3. Open the notebook in VS Code or Jupyter with a Python kernel that has NumPy, pandas, Matplotlib, and scikit-learn. Run the cells from top to bottom.

The notebook uses the `TRANSFER` and `CASH_OUT` rows from the full PaySim file and makes a local training and validation split. Model tuning can take several minutes.
