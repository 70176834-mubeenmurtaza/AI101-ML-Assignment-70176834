# B2 — Wine Critic Score Prediction

Pool B regression task using Wine Enthusiast reviews. Download Kaggle dataset `zynicide/wine-reviews` and place `winemag-data-130k-v2.csv` in `data/`. The notebook includes pre-split deduplication, 80/10/10 splits, metadata/text/combined ablations, mean baseline, Ridge/SGD, MAE/RMSE/R², residual plots and score-band errors.

Run in Python 3.11. Dataset is not committed. Metrics are generated when the notebook is executed.