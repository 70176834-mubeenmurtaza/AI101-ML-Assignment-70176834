# B3 — Clothing Review Rating Prediction

Pool B five-class ordinal classification. Download Kaggle `nicapotato/womens-ecommerce-clothing-reviews` and place the CSV in `data/Womens Clothing E-Commerce Reviews.csv`. The notebook drops empty review text, merges title/text, excludes Recommended IND, uses stratified 70/15/15 split, compares structured/text/combined ablations, class weighting, Logistic Regression/Linear SVM, 5-class metrics, ordinal MAE and 3-class reframing.

Run in Python 3.11. Metrics are generated on execution; raw data is not committed.