# 🧠 AI-101 | Machine Learning & NLP Portfolio

### End-to-End Machine Learning • Fraud Detection • Neural Machine Translation

<p align="center">
  <img src="https://img.shields.io/badge/AI--101-Machine%20Learning-243B67?style=for-the-badge&logo=google-scholar&logoColor=white" />
  <img src="https://img.shields.io/badge/University_of_Lahore-UOL-5B4B8A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Submission-Final-168C83?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-NLP-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Google-Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" />
</p>

---

## 👩‍💻 Student & Course Information

| Attribute | Details |
|:---|:---|
| **Student Name** | Mubeen Murtaza |
| **Roll Number** | 70176834 |
| **Program** | BS Embedded Systems |
| **Department** | Department of Intelligent Systems |
| **University** | The University of Lahore (UOL) |
| **Section** | C |
| **Course** | AI-101 — Machine Learning |
| **Selected Tasks** | A1 · B1 · C1 |

---

## 📌 Project Overview

This repository presents three practical machine learning projects covering structured data classification, imbalanced text-based fraud detection, and neural machine translation.

| Task | Project | Learning Domain |
|:---:|:---|:---|
| **A1** | Breast Cancer Diagnosis | Supervised Learning |
| **B1** | Fake Job Postings Detection | NLP + Structured Data |
| **C1** | English-to-Urdu Translation | Neural Machine Translation |

---

## 🏆 Experimental Results

### A1 — Breast Cancer Diagnosis

**Dataset:** Breast Cancer Wisconsin Diagnostic Dataset

| Metric | Test Result |
|:---|---:|
| Accuracy | **97.37%** |
| Precision | **97.56%** |
| Recall | **95.24%** |
| F1-Score | **96.39%** |
| ROC-AUC | **99.54%** |

**Models:** Logistic Regression · SVM (RBF) · Random Forest

**Key techniques:** EDA, feature scaling, stratified splitting, cross-validation, hyperparameter tuning and threshold analysis.

📂 [Explore A1 Project](A1_Breast_Cancer/)

### B1 — Fake Job Postings Detection

**Dataset:** EMSCAD — 17,880 job postings

| Metric | Test Result |
|:---|---:|
| Accuracy | **99.03%** |
| Precision | **95.61%** |
| Recall | **83.85%** |
| F1-Score | **89.34%** |

**Best Model:** Combined Text + Structured Linear SVM

**Key techniques:** Text preprocessing, TF-IDF, feature engineering, class balancing, cross-validation and feature ablation.

📂 [Explore B1 Project](B1_Fake_Job_Postings/)

### C1 — English-to-Urdu Neural Machine Translation

**Dataset:** OPUS-100 (English–Urdu)

| Model | BLEU | chrF |
|:---|---:|---:|
| GRU — Greedy Search | 2.01 | 13.54 |
| GRU — Beam Search | 2.36 | 13.98 |
| MarianMT — Pretrained | **25.54** | **46.24** |

**Architectures:** GRU Encoder–Decoder with Bahdanau Attention · Helsinki-NLP MarianMT

**Key techniques:** Text cleaning, word-level tokenization, teacher forcing, greedy decoding, beam search and attention visualization.

📂 [Explore C1 Project](C1_English_Urdu_Translation/)

---

## 🛠️ Technologies & Tools

| Category | Technologies |
|:---|:---|
| Programming | Python |
| Data Processing | NumPy, Pandas |
| Classical ML | Scikit-learn |
| Deep Learning | PyTorch |
| NLP & Translation | Hugging Face Transformers, SentencePiece |
| Visualization | Matplotlib, Seaborn |
| Development | Google Colab, Jupyter Notebook |
| Version Control | Git & GitHub |

---

## 📁 Repository Structure

```text
AI101-ML-Assignment-70176834/
│
├── A1_Breast_Cancer/
│   ├── A1_Breast_Cancer_Diagnosis.ipynb
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── README.md
│
├── B1_Fake_Job_Postings/
│   ├── B1_Fake_Job_Postings.ipynb
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── README.md
│
├── C1_English_Urdu_Translation/
│   ├── AI101_C1_English_to_Urdu_Translation.ipynb
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── README.md
│
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 How to Run

1. Open the required project folder.
2. Open its Jupyter Notebook (`.ipynb`) in Google Colab.
3. Install the required dependencies.
4. Run the notebook cells in sequence.
5. Review the generated outputs, evaluation metrics and visualizations.

**Dependencies:** See [`requirements.txt`](requirements.txt).

## 📜 Academic Integrity & AI Use

All project work is documented through notebooks, evaluation results and reports. AI assistance, where used, is disclosed in [`AI_DISCLOSURE.md`](AI_DISCLOSURE.md).

---

<p align="center">
  <b>AI-101 | Machine Learning Assignment</b><br/>
  <sub>Department of Intelligent Systems · The University of Lahore</sub><br/>
  <sub>Submitted by Mubeen Murtaza · 70176834</sub>
</p>
