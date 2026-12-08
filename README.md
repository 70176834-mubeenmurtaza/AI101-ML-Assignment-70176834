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

**Graded tasks:** A1, B1 and C1 (one from each pool). **Bonus tasks attempted:** A2, A3, B2, B3, C2 and C3. A2 has a verified executed notebook and PDF report. A3 has an executed notebook and a results-based Markdown report; a PDF export is still to be added. B2 and B3 have saved evaluation results and PDF reports. C2 and C3 notebooks and their generated PDF reports are present in this repository; verify that the committed notebooks include the latest Colab outputs before final submission.

| Task | Project | Category | Status |
|:--|:--|:--|:--|
| A1 | Breast Cancer Diagnosis | Classification | Graded task |
| A2 | Concrete Strength Prediction | Regression | Executed notebook + PDF report |
| A3 | Dry Bean Variety Recognition | Multiclass classification | Executed notebook + Markdown report; PDF export not in repository |
| B1 | Fake Job Postings Detection | Text + structured classification | Graded task |
| B2 | Wine Critic Score Prediction | Text + metadata regression | Results + PDF report |
| B3 | Clothing Review Rating Prediction | Ordinal classification | Results + PDF report |
| C1 | English-to-Urdu Translation | Neural machine translation | Graded task |
| C2 | BBC News Summarisation (XSum) | Abstractive summarisation | Notebook + PDF report present; latest executed outputs still need upload |
| C3 | Flickr8k Image Captioning | Image-to-text | Notebook + PDF report present; verify latest executed outputs |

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
XSum dataset pilot (500 training / 100 validation / 100 test examples), Lead-1 baseline, custom GRU attention model and pretrained T5-small inference (not fine-tuned). The notebook was run in Google Colab and includes a results-based PDF report-generation cell.

[Open C2](C2_XSum_Summarisation/)

### C3 — Flickr8k Image Captioning
1,000-image Flickr8k pilot, image-level data split, frozen ResNet-18 and EfficientNet-B0 feature extraction, LSTM caption decoder, and greedy/beam decoding. The notebook was run in Google Colab and includes a results-based PDF report-generation cell.

[Open C3](C3_Flickr8k_Image_Captioning/)

---

## REPORT AND EXECUTION STATUS

The assignment requires an executed notebook and a maximum-two-page, double-column PDF report for each task.

- **A1, B1 and C1:** graded-task notebooks and PDF reports are present in the repository.
- **A2:** executed notebook and PDF report are present.
- **A3:** notebook and results-based Markdown report are present; its PDF export still needs to be added.
- **B2 and B3:** saved evaluation results and PDF reports are present.
- **C2:** notebook contains saved cell outputs and its PDF report is present. **C3:** PDF report is present, but the committed notebook currently has no saved cell outputs; upload the executed Colab `.ipynb` before submission. **A3:** a PDF report has been prepared locally; add it to `A3_Dry_Bean/report/`.

No C2/C3 metric values are stated here because the actual result values have not yet been added to the repository.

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
├── A1_Breast_Cancer/
├── A2_Concrete_Strength/
├── A3_Dry_Bean/
├── B1_Fake_Job_Postings/
├── B2_Wine_Reviews/
├── B3_Clothing_Reviews/
├── C1_English_Urdu_Translation/
├── C2_XSum_Summarisation/
├── C3_Flickr8k_Image_Captioning/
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
