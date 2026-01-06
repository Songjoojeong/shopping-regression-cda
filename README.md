# shopping-regression-cda
# Shopping Behavior Regression & CDA (Logistic)

This repository organizes the analysis code from the team report:
- Regression modeling (OLS / Log-OLS / WLS)
- Variable selection (Backward: t-stat, AIC/BIC)
- CDA for High80 classification (Logistic + Sens/Spec/PPV/NPV)

## Project Structure
- `src/00_load_preprocess.py`: Load CSV and rename columns
- `src/01_eda.py`: EDA plots (histograms, group means, correlation heatmap)
- `src/02_regression_models.py`: OLS/Log-OLS/WLS + basic diagnostics
- `src/03_variable_selection.py`: Backward elimination functions
- `src/04_cda_logistic.py`: High80 logistic + confusion metrics

## Setup
```bash
pip install -r requirements.txt
