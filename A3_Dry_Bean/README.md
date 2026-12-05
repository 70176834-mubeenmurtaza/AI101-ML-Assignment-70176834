# A3 — Dry Bean Variety Recognition

**Course:** AI-101 · Fall 2026  
**Task:** Supervised 7-class classification  
**Dataset:** UCI Dry Bean Dataset (ID 602), 13,611 rows and 16 numeric shape features.

## Notebook
Run `A3_Dry_Bean_Recognition.ipynb` from top to bottom in Python 3.11 or Google Colab.

## Assignment coverage
- Class counts, summary statistics, correlation matrix, per-class box plots and 2-D PCA visualization
- Stratified 70/15/15 train/validation/test split (seed 42)
- Standardization fitted on training data only
- Logistic Regression, RBF SVM and Random Forest, with and without balanced class weights
- Validation macro-F1 model selection and one final test evaluation
- Accuracy, macro-F1, weighted-F1, per-class metrics and 7×7 confusion matrix
- PCA ablation at 2, 4, 8 and 16 components
- Confusion-pair and feature-median error analysis

No metric values are claimed until the notebook has been executed. The held-out test set is not used for tuning.

## Dataset
See [data/README.md](data/README.md). Install with `pip install ucimlrepo numpy pandas matplotlib seaborn scikit-learn jupyter`.
