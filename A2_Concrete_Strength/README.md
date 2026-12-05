# A2 — Concrete Compressive Strength Prediction

**Course:** AI-101 · Fall 2026  
**Learning setting:** Supervised regression  
**Dataset:** UCI Concrete Compressive Strength (ID 165) — 1,030 samples, 8 numeric inputs, target in MPa.

## Objective
Predict concrete compressive strength from cement, blast-furnace slag, fly ash, water, superplasticiser, coarse aggregate, fine aggregate, and sample age.

## Notebook
Open `A2_Concrete_Strength_Prediction.ipynb` and run all cells from top to bottom.

## Assignment coverage
- EDA: distributions, correlation heatmap, target correlations, strength vs age, and strength vs water/cement ratio
- Feature engineering: water/cement ratio and log(age)
- Fixed 80/20 train/test split (random seed 42)
- Linear Regression baseline, Polynomial Features + Ridge, Random Forest, and MLPRegressor
- 5-fold CV and hyperparameter tuning for Polynomial Ridge and Random Forest on training data only
- Test MAE, RMSE and R²; CV RMSE mean ± standard deviation
- Predicted-vs-actual, residual, age-group error analysis, and permutation feature importance

## Dataset access
The notebook downloads the official UCI dataset using `ucimlrepo` (dataset ID 165). No dataset file is committed here; this keeps the repository lightweight and avoids redistributing a copy unnecessarily.

## Install
```bash
pip install ucimlrepo numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Reproducibility
Random seed is fixed at 42. Hyperparameter selection uses training data only. The held-out test set is reserved for final evaluation. Run the notebook to produce actual metrics and plots; no unverified scores are stated in this README.
