# AI-101 Machine Learning Assignment

## A1 – Breast Cancer Diagnosis Using Machine Learning

This project uses machine learning algorithms to classify breast cancer tumors as benign or malignant using the Breast Cancer Wisconsin Diagnostic dataset.

### Dataset
- Samples: 569
- Features: 30
- Classes: Benign and Malignant

### Machine Learning Models
1. Logistic Regression
2. Support Vector Machine (RBF)
3. Random Forest

### Techniques
- Exploratory Data Analysis (EDA)
- Stratified Train-Test Split
- Feature Scaling
- 5-Fold Stratified Cross-Validation
- Grid Search Hyperparameter Tuning
- Model Evaluation
- Threshold Analysis
- Feature Importance
- Correlation-Based Feature Selection

### Best Test Result
Logistic Regression achieved:
- Accuracy: 97.37%
- Precision: 97.56%
- Recall: 95.24%
- F1-Score: 96.39%
- ROC-AUC: 99.54%

### Tools and Libraries
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

### Project File
`A1_Breast_Cancer_Diagnosis.ipynb`
---

## B1 – Fake Job Postings Detection

This project uses machine learning to classify job postings as real or fake using the EMSCAD dataset.

### Machine Learning Models
1. Logistic Regression
2. Linear Support Vector Machine
3. Complement Naive Bayes

### Techniques
- Text Preprocessing
- TF-IDF Feature Extraction
- Structured Feature Engineering
- Stratified Train-Test Split
- Cross-Validation
- Model Evaluation
- Feature Ablation Analysis

### Best Test Result
Combined Text and Structured SVM:
- Accuracy: 99.03%
- Precision: 95.61%
- Recall: 83.85%
- F1-Score: 89.34%

### Project Files
`B1_Fake_Job_Postings/`

---

## C1 – English-to-Urdu Neural Machine Translation

This project translates English sentences into Urdu using neural machine translation.

### Models
1. GRU Encoder-Decoder with Bahdanau Attention
2. Pretrained Helsinki-NLP MarianMT

### Techniques
- OPUS-100 Dataset
- Text Cleaning and Preprocessing
- Word-Level Tokenization
- Teacher Forcing
- Greedy and Beam Search Decoding
- BLEU and chrF Evaluation
- Attention Visualization

### Results
| Model | BLEU | chrF |
|---|---:|---:|
| GRU (Greedy) | 2.01 | 13.54 |
| GRU (Beam Search) | 2.36 | 13.98 |
| MarianMT | 25.54 | 46.24 |

### Project Files
`C1_English_Urdu_Translation/`

---

## Student Information

- **Name:** Mubeen Murtaza
- **Roll Number:** 70176834
- **Section:** C
- **Program:** BS Embedded Systems
- **University:** University of Lahore

## How to Run

1. Open the required `.ipynb` notebook in Google Colab.
2. Install the libraries listed in `requirements.txt`.
3. Run the notebook cells in order.
