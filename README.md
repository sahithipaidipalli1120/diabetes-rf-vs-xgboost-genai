# Diabetes Risk Classification with Random Forest and XGBoost

This repository contains two Jupyter notebooks, one built with ChatGPT and one with Claude, that train, tune and compare Random Forest and XGBoost classifiers on a diabetes screening dataset of 776 patient records with 8 input features and 1 binary outcome.

## What's in the repo

| File | Description |
|---|---|
| `25024356_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25024356_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns to short snake_case names.
2. **Cleans** the data by parsing unit tags (mg/dL, kg/m2), comma decimals, quoted numerics and sentinel codes (-999, "zero", "?"), and normalises ten outcome-label variants into a binary target; only eight exact duplicate records are removed, leaving 768 of the 776 rows.
3. **Explores** the data with three plots: class balance, feature distributions and the correlation matrix.
4. **Trains** Random Forest and XGBoost inside a sklearn Pipeline (regression imputer, then model), so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with GridSearchCV and 10-fold stratified cross-validation, scored by F2, at two train/test split fractions (85/15 and 75/25).
6. **Evaluates** with confusion matrices, log loss per boosting round, learning curves, ROC and Precision-Recall curves, split sensitivity, a tuned decision threshold, permutation importance and a profile of misclassified patients.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session, then choose Runtime > Run all. Takes 2 to 4 minutes end to end.

### Local

```
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run each one from top to bottom.

## Reproducibility

Random seeds are fixed to 29 in both notebooks, and every train/test split and cross-validation fold is stratified on the outcome label. Running either notebook top to bottom produces the same numbers reported in the accompanying write up. Class-weighted Random Forests give different results under scikit-learn 1.9 and later, so `requirements.txt` pins scikit-learn to versions 1.6 to 1.8.
