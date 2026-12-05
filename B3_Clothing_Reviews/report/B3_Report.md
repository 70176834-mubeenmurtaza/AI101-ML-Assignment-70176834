# B3 — Clothing Review Rating Prediction

## Introduction and problem statement
This task predicts a customer's 1–5 star clothing review rating from review text and structured review metadata. It is a five-class, imbalanced classification problem.

## Dataset
The Women's Clothing E-Commerce Reviews dataset contains **23,486 rows and 11 columns**. The target is `Rating`. The target distribution is: 1 star 842, 2 stars 1,565, 3 stars 2,871, 4 stars 5,077, and 5 stars 13,131. Missing values include Title (3,810), Review Text (845), and 14 rows each in Division Name, Department Name, and Class Name.

The row index column was removed. `Recommended IND` was excluded because it can leak information closely associated with the rating.

## Methodology
A stratified 70%/15%/15% train/validation/test split was used with random state 42 (16,440 / 3,523 / 3,523 rows). Text features were produced with TF-IDF (word unigrams and bigrams, maximum 20,000 features, min_df=2, sublinear_tf enabled). Structured features included age, log-transformed positive feedback count, review/title lengths, and one-hot encoded product categories. Imputation and feature fitting were performed using training data only.

A class-weighted multinomial Logistic Regression model (C=2.0, lbfgs solver) was evaluated with three feature configurations.

## Test results
| Feature set | Accuracy | Macro-F1 | Weighted-F1 | Ordinal MAE |
|---|---:|---:|---:|---:|
| Metadata only | 0.2932 | 0.2167 | 0.3353 | 1.4871 |
| Text only | 0.6145 | 0.4513 | 0.6185 | 0.4820 |
| Combined | 0.6148 | 0.4472 | 0.6192 | 0.4845 |

## Analysis and conclusion
Review text carries most of the predictive signal. Adding structured metadata gives a very small accuracy/weighted-F1 improvement but does not improve macro-F1 or ordinal MAE over text-only features. The difference between weighted-F1 and macro-F1 reflects the imbalanced target distribution, especially the large number of 5-star reviews. The combined model is therefore not clearly superior across all metrics. Future work should tune class-specific decision thresholds, test linear SVM models, and explore ordinal classification.

## AI use disclosure
AI assistance was used to help organize the workflow, debug code, and draft explanatory documentation. Dataset processing, model fitting, and the metrics reported above were executed on the supplied dataset.

## References
1. Women's Clothing E-Commerce Reviews dataset, Kaggle: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
2. scikit-learn documentation: https://scikit-learn.org/stable/
