# 🧠 AI-101 | MACHINE LEARNING & NLP PORTFOLIO

### Building Intelligent Solutions Through Machine Learning, Fraud Detection & Neural Machine Translation

<p align="center">
  <img src="https://img.shields.io/badge/AI--101-Machine%20Learning-2563EB?style=for-the-badge&logo=artificialintelligence&logoColor=white" />
  <img src="https://img.shields.io/badge/Portfolio-Fall%202026-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge&logo=github" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
</p>

---

## 👩‍💻 Student & Course Information

| **Attribute** | **Details** |
|:---|:---|
| 🎓 Student Name | **Mubeen Murtaza** |
| 🆔 Roll Number | **70176834** |
| 📚 Section | **C** |
| 💻 Program | BS Embedded Systems |
| 🏛️ University | University of Lahore |
| 📖 Course | AI-101 — Machine Learning |
| 🧩 Selected Tasks | A1 · B1 · C1 |

---

## 🚀 Project Overview

This repository presents three machine learning projects developed for the AI-101 Machine Learning Assignment.

Each project explores a different area of intelligent computing, including medical classification, fraudulent job detection, and neural language translation.

<p align="center">
  <img src="https://img.shields.io/badge/Task%20A1-Breast%20Cancer%20Diagnosis-0D9488?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Task%20B1-Fake%20Job%20Detection-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Task%20C1-English--Urdu%20NMT-7C3AED?style=for-the-badge" />
</p>

## 📂 Project Deliverables

| Task | Project | Dataset | Project Files |
|:---:|:---|:---|:---|
| 🩺 **A1** | Breast Cancer Diagnosis | Wisconsin Diagnostic | [📁 Explore A1](A1_Breast_Cancer/) |
| 🔍 **B1** | Fake Job Postings Detection | EMSCAD | [📁 Explore B1](B1_Fake_Job_Postings/) |
| 🌐 **C1** | English-to-Urdu Translation | OPUS-100 | [📁 Explore C1](C1_English_Urdu_Translation/) |

---

## 🏆 Experimental Highlights & Results

### 🩺 A1 — Breast Cancer Diagnosis

<kbd>Supervised Learning</kbd> <kbd>Binary Classification</kbd>

**Objective:** Classify breast tumors as benign or malignant.

- Dataset: 569 samples and 30 features.
- Models: Logistic Regression, RBF SVM and Random Forest.
- Techniques: EDA, feature scaling, stratified cross-validation, Grid Search and threshold analysis.

**Best Test Model: Logistic Regression**

| Evaluation Metric | Test Score |
|:---|---:|
| Accuracy | **97.37%** |
| Precision | **97.56%** |
| Recall | **95.24%** |
| F1-Score | **96.39%** |
| ROC-AUC | **99.54%** |

[📂 View A1 Notebook, Report & Files](A1_Breast_Cancer/)

---

### 🔍 B1 — Fake Job Postings Detection

<kbd>Natural Language Processing</kbd> <kbd>Imbalanced Classification</kbd>

**Objective:** Identify fraudulent job advertisements using text and structured information.

- Dataset: EMSCAD — 17,880 job postings.
- Models: Logistic Regression, Linear SVM and Complement Naive Bayes.
- Techniques: Text preprocessing, TF-IDF, structured feature engineering, cross-validation and feature ablation.

**Best Test Model: Combined Text + Structured SVM**

| Evaluation Metric | Test Score |
|:---|---:|
| Accuracy | **99.03%** |
| Precision | **95.61%** |
| Recall | **83.85%** |
| F1-Score | **89.34%** |

[📂 View B1 Notebook, Report & Files](B1_Fake_Job_Postings/)

---

### 🌐 C1 — English-to-Urdu Neural Machine Translation

<kbd>Deep Learning</kbd> <kbd>Sequence-to-Sequence</kbd> <kbd>Attention</kbd>

**Objective:** Translate English sentences into Urdu using neural machine translation.

- Dataset: OPUS-100 (English-Urdu).
- Model 1: GRU Encoder-Decoder with Bahdanau Attention.
- Model 2: Pretrained Helsinki-NLP MarianMT.
- Techniques: Word-level tokenization, teacher forcing, greedy decoding and beam search.

**Test Results**

| Model | BLEU | chrF |
|:---|---:|---:|
| GRU — Greedy | 2.01 | 13.54 |
| GRU — Beam Search | 2.36 | 13.98 |
| MarianMT | **25.54** | **46.24** |

[📂 View C1 Notebook, Report & Files](C1_English_Urdu_Translation/)

---

## 🧰 Technical Skills Demonstrated

| Area | Tools & Techniques |
|:---|:---|
| Data Analysis | NumPy, Pandas, EDA |
| Machine Learning | Logistic Regression, SVM, Naive Bayes, Random Forest |
| NLP | Text Cleaning, TF-IDF, Tokenization |
| Deep Learning | PyTorch, GRU, Encoder-Decoder, Attention |
| Translation | MarianMT, Greedy & Beam Search |
| Evaluation | Accuracy, Precision, Recall, F1, ROC-AUC, BLEU, chrF |
| Visualization | Matplotlib, Seaborn |
| Development | Google Colab, Jupyter Notebook, GitHub |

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

1. Open the required project folder.
2. Open its Jupyter Notebook in Google Colab.
3. Install the dependencies listed in `requirements.txt`.
4. Follow the notebook instructions for dataset access.
5. Run the cells sequentially to reproduce the experiments.

---

## 📜 Academic Integrity & AI Use Disclosure

Academic work, experiments, model evaluation and project reports are documented in their respective task folders.

AI assistance was used for learning support, debugging, code explanations and documentation. Further details are available in:

📄 [AI Use Disclosure](AI_DISCLOSURE.md)

---

## 🎯 Final Submission

<p align="center">
  <a href="https://github.com/70176834-mubeenmurtaza/AI101-ML-Assignment-70176834/releases/tag/v1.0-final">
    <img src="https://img.shields.io/badge/VIEW%20FINAL%20SUBMISSION-v1.0--final-16A34A?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

<p align="center">
  <b>AI-101 Machine Learning Assignment · Fall 2026</b><br/>
  <sub>Designed & Developed by Mubeen Murtaza</sub>
</p>
