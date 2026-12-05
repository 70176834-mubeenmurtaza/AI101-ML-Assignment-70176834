# B3 — Clothing Review Rating Prediction

Pool B five-class classification of customer clothing review ratings (1–5).

## Dataset
Download the Kaggle dataset `nicapotato/womens-ecommerce-clothing-reviews` and place `Womens Clothing E-Commerce Reviews.csv` in `data/` (or beside the notebook). Raw data is not committed.

## Method
The notebook retains rows with missing review text by filling text fields with empty strings, removes the original row-index column, and excludes `Recommended IND` to avoid leakage. It uses a stratified 70/15/15 split (seed 42), train-only preprocessing, TF-IDF word uni/bigrams, structured metadata, and class-weighted Logistic Regression. It compares metadata-only, text-only, and combined feature sets using accuracy, macro-F1, weighted-F1, and ordinal MAE.

## Verified baseline output
- [Experiment report](report/B3_Report.md)
- [Machine-readable metrics](report/B3_results.json)

The PDF report and plots are generated in the working output folder. The reported figures are baseline results, not a claim that hyperparameter tuning is complete.

Run with Python 3.11 and the packages listed in the notebook.
