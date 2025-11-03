# ConnectSphere Digital — CTR Prediction (Click-Through Rate Prediction)

Predicting user ad clicks to optimize targeting and ROAS using logistic regression on user demographics and behaviour.

## Overview
This project builds a logistic regression model to predict ad click-through using features such as Age, Area Income, Daily Time Spent on Site, Daily Internet Usage, and time-derived features (Hour, Day of Week) from Timestamp. The pipeline includes EDA, feature engineering, stratified train/test split, and evaluation with accuracy, precision, recall, ROC-AUC, and confusion matrix.

## Key results
- Test accuracy ≈ 97.67%
- ROC–AUC ≈ 0.99
- Balanced precision/recall across classes (see classification report and confusion matrix)

## Files
- `notebooks/Click-Through _Rate_Optimization.ipynb` — full workflow with analysis and results
- `reports/Problem_Statement/ConnectSphere Digital Project.pdf` — problem statement
- `reports/figures/` — ROC/PR curves, confusion matrix (exported)
- `dataset/` — use `advertising.csv` at project root.

## How to run
1. Python 3.10+; install dependencies:
   pip install -r requirements.txt
2. Place `advertising.csv` at the project root or in `dataset/`.
3. Open the `Click-Through _Rate_Optimization.ipynb` in `notebook/` and run all cells.

## Notes
- Stratified holdout evaluation; future work: calibration and threshold tuning for business targets (e.g., targeting top propensity deciles).
