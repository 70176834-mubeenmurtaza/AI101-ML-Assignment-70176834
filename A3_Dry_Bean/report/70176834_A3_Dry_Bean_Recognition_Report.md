# Dry Bean Variety Recognition Using Classical Machine Learning

**AI-101 · Task A3 · Student ID: 70176834**

## Abstract
This study evaluates supervised machine-learning methods for classifying seven dry-bean varieties from geometric shape measurements. A stratified train/validation/test split was used, with preprocessing fitted on training data only. RBF Support Vector Machine (SVM) achieved the highest validation macro-F1 and was selected for final testing. It obtained 92.31% test accuracy and 0.9343 macro-F1. A PCA ablation showed that eight components retained the best validation macro-F1.

## I. Introduction
Dry-bean varieties can be distinguished using image-derived geometric characteristics. Automated classification can support sorting and quality-control workflows. This is a seven-class supervised classification problem in which each row represents a bean and the target is its variety.

## II. Dataset and exploratory analysis
The UCI Dry Bean dataset contains 13,611 observations, 16 numeric shape features, and seven classes. Class counts were DERMASON (3,546), SIRA (2,636), SEKER (2,027), HOROZ (1,928), CALI (1,630), BARBUNYA (1,322), and BOMBAY (522). No missing values were reported. Area, ConvexArea, EquivDiameter, Perimeter, and MinorAxisLength were among the strongest univariate features by ANOVA F-score. Exploratory plots included class counts, feature distributions, correlation analysis, and PCA.

## III. Methodology
The data were split with stratification into 70% training (9,527), 15% validation (2,042), and 15% test (2,042), using seed 42. Standardization was fitted on training data only. Logistic Regression, RBF SVM, and Random Forest were compared, each with unweighted and balanced-class variants. Validation macro-F1 was the selection criterion; the held-out test set was used once for final reporting.

## IV. Validation model selection

| Model | Validation accuracy | Validation macro-F1 |
|---|---:|---:|
| RBF SVM (none) | 0.9270 | 0.9397 |
| RBF SVM (balanced) | 0.9246 | 0.9383 |
| Logistic Regression (none) | 0.9236 | 0.9366 |
| Logistic Regression (balanced) | 0.9197 | 0.9343 |
| Random Forest (balanced) | 0.9187 | 0.9327 |
| Random Forest (none) | 0.9167 | 0.9307 |

RBF SVM without class weighting was selected because it produced the highest validation macro-F1 (0.9397).

## V. Final test results

| Metric | Test result |
|---|---:|
| Accuracy | 0.9231 |
| Macro-F1 | 0.9343 |
| Weighted-F1 | 0.9232 |

Class-wise test F1 was 0.9160 (BARBUNYA), 1.0000 (BOMBAY), 0.9265 (CALI), 0.9175 (DERMASON), 0.9589 (HOROZ), 0.9521 (SEKER), and 0.8689 (SIRA). SIRA was weakest, with recall 0.8810. BOMBAY should be interpreted cautiously because its test support was 78 examples.

## VI. PCA ablation and error analysis
PCA was evaluated with 2, 4, 8, and 16 components. Validation macro-F1 was 0.8567, 0.8975, 0.9397, and 0.9397, respectively. Eight components explained 99.93% of variance and retained the best validation macro-F1. The most frequent test confusions were DERMASON predicted as SIRA (44 cases) and SIRA predicted as DERMASON (31 cases). Their median geometric measurements overlap, plausibly explaining some errors. BARBUNYA/CALI was another smaller confusion pair.

## VII. Conclusion
The selected RBF SVM achieved 92.31% accuracy and 0.9343 macro-F1 on the held-out test set. PCA suggests that eight components can preserve validation performance while reducing dimensionality. Remaining errors are concentrated mainly between DERMASON and SIRA. Future work could test calibrated probabilities, nested cross-validation, and additional image-level descriptors.

## References
1. M. Koklu and I. A. Ozkan, “Multiclass classification of dry beans using computer vision and machine learning techniques,” *Computers and Electronics in Agriculture*, vol. 174, 2020.
2. UCI Machine Learning Repository, “Dry Bean Dataset,” ID 602.
3. F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” *JMLR*, vol. 12, pp. 2825–2830, 2011.

**AI-use disclosure:** Generative AI assistance was used for language editing and report formatting. Dataset analysis, model selection, and numerical results are taken from the executed notebook.
