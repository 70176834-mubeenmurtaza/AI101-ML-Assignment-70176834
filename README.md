# 🧠 AI-101 | Machine Learning & NLP Portfolio

### End-to-End Machine Learning, Fraud Detection & Neural Machine Translation

**Student:** Mubeen Murtaza  
**Roll Number:** 70176834  
**Section:** C  
**Program:** BS Embedded Systems  
**University:** University of Lahore

---

## 🚀 Project Overview

This repository contains three machine learning projects completed as part of the AI-101 Machine Learning Assignment.

The projects cover tabular classification, imbalanced fake job posting detection, and English-to-Urdu neural machine translation.

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy & Pandas
- Scikit-learn
- PyTorch
- Hugging Face Transformers
- Matplotlib & Seaborn
- SacreBLEU & chrF

---

## 📋 Student & Course Information

| Attribute | Details |
|---|---|
| Student Name | Mubeen Murtaza |
| Roll Number | 70176834 |
| Section | C |
| Program | BS Embedded Systems |
| University | University of Lahore |
| Course | AI-101 — Machine Learning |
| Selected Tasks | A1, B1, C1 |

---

## 📂 Project Deliverables

| Task | Project | Dataset | Notebook / Report |
|---|---|---|---|
| A1 | Breast Cancer Diagnosis | Breast Cancer Wisconsin | [Notebook & Files](A1_Breast_Cancer/) |
| B1 | Fake Job Postings Detection | EMSCAD | [Notebook & Files](B1_Fake_Job_Postings/) |
| C1 | English-to-Urdu Translation | OPUS-100 (en-ur) | [Notebook & Files](C1_English_Urdu_Translation/) |

---

## 🏆 Experimental Highlights

### A1 — Breast Cancer Diagnosis

**Problem:** Classifying breast tumors as benign or malignant.

- Dataset: 569 samples and 30 features.
- Models: Logistic Regression, RBF SVM, Random Forest.
- Techniques: EDA, feature scaling, cross-validation, Grid Search and threshold analysis.

**Best Test Results — Logistic Regression**

| Metric | Score |
|---|---:|
| Accuracy | 97.37% |
| Precision | 97.56% |
| Recall | 95.24% |
| F1-Score | 96.39% |
| ROC-AUC | 99.54% |

### B1 — Fake Job Postings Detection

**Problem:** Detecting fraudulent job advertisements.

- Dataset: EMSCAD — 17,880 job postings.
- Models: Logistic Regression, Linear SVM, Complement Naive Bayes.
- Techniques: Text preprocessing, TF-IDF, structured feature engineering and feature ablation.

**Best Test Results — Combined Text and Structured SVM**

| Metric | Score |
|---|---:|
| Accuracy | 99.03% |
| Precision | 95.61% |
| Recall | 83.85% |
| F1-Score | 89.34% |

### C1 — English-to-Urdu Neural Machine Translation

**Problem:** Translating English sentences into Urdu.

- Dataset: OPUS-100 (English-Urdu).
- Model 1: GRU Encoder-Decoder with Bahdanau Attention.
- Model 2: Pretrained Helsinki-NLP MarianMT.
- Techniques: Word-level tokenization, teacher forcing, greedy decoding and beam search.

**Test Results**

| Model | BLEU | chrF |
|---|---:|---:|
| GRU (Greedy) | 2.01 | 13.54 |
| GRU (Beam Search) | 2.36 | 13.98 |
| MarianMT | 25.54 | 46.24 |

---

## 📁 Repository Structure

```text
AI101-ML-Assignment-70176834/
│
├── A1_Breast_Cancer/
│   ├── data/
│   ├── figures/
│   ├── report/
│   ├── A1_Breast_Cancer_Diagnosis.ipynb
│   └── README.md
│
├── B1_Fake_Job_Postings/
│   ├── data/
│   ├── figures/
│   ├── report/
│   ├── B1_Fake_Job_Postings.ipynb
│   └── README.md
│
├── C1_English_Urdu_Translation/
│   ├── data/
│   ├── figures/
│   ├── report/
│   ├── AI101_C1_English_to_Urdu_Translation.ipynb
│   └── README.md
│
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ▶️ How to Run

1. Open the required Jupyter Notebook.
2. Select Google Colab or a compatible Jupyter environment.
3. Install dependencies using `requirements.txt`.
4. Run notebook cells in sequential order.
5. Follow the dataset instructions documented in each task folder.

---

## 📜 Academic Integrity & AI Use Disclosure

All project implementations, experiments, evaluation results and reports are documented in their respective task folders.

AI assistance was used for learning support, debugging, documentation and report preparation. Details are provided in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).

---

## 🎓 Final Submission

**AI-101 Machine Learning Assignment — Fall 2026**

[View Final Release — v1.0-final](https://github.com/70176834-mubeenmurtaza/AI101-ML-Assignment-70176834/releases/tag/v1.0-final)

