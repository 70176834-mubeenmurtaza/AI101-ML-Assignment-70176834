 <div align="center">

# AI / ML PROJECT PORTFOLIO

### Applied Machine Learning · Fall 2026

**MUBEEN MURTAZA**  
BS Embedded Systems | University of Lahore

`AI-101` `MACHINE LEARNING` `DEEP LEARNING` `NLP`

---

*Exploring intelligent solutions through data, algorithms and neural networks.*

</div>

## PROJECT OVERVIEW

**Graded tasks:** A1, B1 and C1 (one from each pool). **Bonus tasks attempted:** A2, A3, B2, B3, C2 and C3. B2 and B3 have saved evaluation results; A2 has a verified executed notebook and report. B2 and B3 have saved evaluation results and reports. A3 has an executed notebook with saved outputs and a results-based Markdown report; its required PDF export is still pending. C2 remains unexecuted and needs a successful run plus PDF report. C3 needs the Flickr8k images and captions before it can be run and reported.

| Task | Project | Category | Status |
|:--|:--|:--|:--|
| A1 | Breast Cancer Diagnosis | Classification | Graded task |
| A2 | Concrete Strength Prediction | Regression | Executed notebook + PDF report |
| A3 | Dry Bean Variety Recognition | Multiclass classification | Executed notebook + Markdown report; PDF pending |
| B1 | Fake Job Postings Detection | Text + structured classification | Graded task |
| B2 | Wine Critic Score Prediction | Text + metadata regression | Results + PDF report |
| B3 | Clothing Review Rating Prediction | Ordinal classification | Results + PDF report |
| C1 | English-to-Urdu Translation | Neural machine translation | Graded task |
| C2 | BBC News Summarisation (XSum) | Abstractive summarisation | Notebook prepared; execution + report pending |
| C3 | Flickr8k Image Captioning | Image-to-text | Notebook prepared; dataset + execution + report pending |

## TASK A — NUMERICAL DATA

### A1 — Breast Cancer Diagnosis
Logistic Regression, SVM and Random Forest; stratified evaluation and ROC analysis. Reported test accuracy in the existing project: 97.37%.

[Open A1](A1_Breast_Cancer/)

### A2 — Concrete Compressive Strength
UCI Concrete dataset; EDA, feature engineering, regression baselines, cross-validation, tuning and MAE/RMSE/R² evaluation.

[Open A2](A2_Concrete_Strength/) · [A2 PDF report](A2_Concrete_Strength/report/70176834_A2_Concrete_Strength_Report.pdf)

### A3 — Dry Bean Variety Recognition
UCI Dry Bean dataset; stratified 70/15/15 split, Logistic Regression, RBF SVM, Random Forest, class-weight comparison and PCA dimensionality study.

[Open A3](A3_Dry_Bean/)

## TASK B — MIXED TEXT AND STRUCTURED DATA

### B1 — Fake Job Postings
TF-IDF and structured features with class-imbalance handling and fraud-class evaluation. Existing project reports test accuracy 99.03% and fraud F1 89.34%.

[Open B1](B1_Fake_Job_Postings/)

### B2 — Wine Critic Score Prediction
Deduplication before splitting; metadata-only, text-only and combined feature ablations. Executed Ridge baseline results are saved in `B2_Wine_Reviews/report/B2_results.json` (MAE 1.132, RMSE 1.441, R² 0.779).

[Open B2](B2_Wine_Reviews/) · [B2 PDF report](B2_Wine_Reviews/report/70176834_B2_Wine_Reviews_Report.pdf)

### B3 — Clothing Review Rating Prediction
Five-class star rating prediction; leakage-safe features (Recommended IND excluded), text/structured ablation, class weighting and three-class reframing.

[Open B3](B3_Clothing_Reviews/) · [B3 PDF report](B3_Clothing_Reviews/report/70176834_B3_Clothing_Reviews_Report.pdf)

## TASK C — SEQUENCE AND IMAGE DATA

### C1 — English-to-Urdu Neural Machine Translation
Custom GRU encoder-decoder with attention compared with pretrained MarianMT. Existing project reports BLEU/chrF evaluations.

[Open C1](C1_English_Urdu_Translation/)

### C2 — BBC News Summarisation
XSum dataset, Lead-1 baseline, custom GRU attention model and fine-tuned T5-small. Run on a GPU runtime and record actual training time and metrics.

[Open C2](C2_XSum_Summarisation/)

### C3 — Flickr8k Image Captioning
Image-level data split, frozen ResNet-50 feature extraction and LSTM caption decoder. GPU runtime recommended.

[Open C3](C3_Flickr8k_Image_Captioning/)

---

## REPORT AND EXECUTION STATUS

The assignment requires one executed notebook and one maximum-two-page double-column PDF report for each task. A2 has a verified executed notebook and PDF report. A3 has executed notebook outputs and a Markdown report with test metrics; its PDF export remains pending. B2 and B3 have saved evaluation results and PDF reports. C2 has been reduced to a small free-CPU pilot (500/100/100) with a custom GRU and pretrained T5 inference; it still needs execution and a results-based PDF report. C3 now includes automatic Flickr8k download and a 1,000-image pilot with ResNet-18 and EfficientNet-B0; it still needs execution and a results-based PDF report. No unverified metrics are claimed.

## TECHNOLOGY & TOOLS

| Area | Technologies |
|:--|:--|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch |
| NLP & Transformers | Hugging Face, NLTK |
| Evaluation | BLEU, chrF, ROC-AUC, F1 |

## REPOSITORY STRUCTURE

```text
AI101-ML-Assignment-70176834/
│
├── A1_Breast_Cancer/
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── A1_Breast_Cancer_Diagnosis.ipynb
│
├── A2_Concrete_Strength/
├── A3_Dry_Bean/
├── B1_Fake_Job_Postings/
├── B2_Wine_Reviews/
├── B3_Clothing_Reviews/
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── B1_Fake_Job_Postings.ipynb
│
├── C1_English_Urdu_Translation/
├── C2_XSum_Summarisation/
├── C3_Flickr8k_Image_Captioning/
│   ├── data/
│   ├── figures/
│   ├── report/
│   └── AI101_C1_English_to_Urdu_Translation.ipynb
│
├── requirements.txt
├── AI_DISCLOSURE.md
└── README.md
```

## REPRODUCIBILITY

```bash
git clone https://github.com/70176834-mubeenmurtaza/AI101-ML-Assignment-70176834.git

cd AI101-ML-Assignment-70176834

pip install -r requirements.txt

jupyter notebook
```

## AUTHOR

| | |
|:--|:--|
| **Name** | Mubeen Murtaza |
| **Roll Number** | 70176834 |
| **Degree** | BS Embedded Systems |
| **Section** | C |
| **Department** | Intelligent Systems |
| **Institution** | University of Lahore |
| **Course** | AI-101 Machine Learning |
| **Semester** | Fall 2026 |

---

<div align="center">

**FROM DATA TO INTELLIGENCE.**

[REPOSITORY](https://github.com/70176834-mubeenmurtaza/AI101-ML-Assignment-70176834) · [FINAL RELEASE v1.0](https://github.com/70176834-mubeenmurtaza/AI101-ML-Assignment-70176834/releases/tag/v1.0-final)

</div>
