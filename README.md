# 🏥 Predicting 30-Day Patient Readmission

A machine learning case study in Python that predicts whether a patient will be readmitted to hospital within 30 days of discharge. Completed as part of the BrightLearn Data Analytics Program (Programming: Python module).

## 📌 Project Overview

A healthcare startup wants to identify patients at risk of readmission so that hospitals can target follow-up care. This project walks through the full workflow: cleaning the data, exploring it, selecting features, building and tuning models, and honestly evaluating the result.

## 🔎 Key Finding

**The available patient data contains almost no signal about readmission.** Every model performed close to random guessing (ROC-AUC about 0.51 on unseen data), so the model should not be used to guide care decisions. The project's main value is showing how to test this properly and report it honestly.

## 🗂️ Dataset

- 3,000 hospital admissions, 10 fields (age, gender, admission type, length of stay, number of diagnoses, blood pressure, blood sugar, previous admissions, readmission outcome)
- About 29% of patients were readmitted
- The data is treated as sensitive patient data and is **not included in this repository** 🔒

## 🛠️ Tools Used

- 🐍 Python (pandas, NumPy)
- 📊 Matplotlib and seaborn for charts
- 🧮 SciPy for statistical tests
- 🤖 scikit-learn for modelling
- ☁️ Databricks notebooks

## 🧭 What I Did

| Step | Summary |
|---|---|
| 🧹 1. Data preprocessing | Audited the data (no missing values, duplicates or inconsistent labels), checked outliers with the IQR rule, encoded categories as 0/1, and did a stratified 80/20 train/test split before scaling |
| 📈 2. Exploratory analysis | Examined distributions, readmission rates by group, box plots by outcome and a correlation heatmap |
| 🎯 3. Feature selection | Used chi-square tests, t-tests, mutual information and random forest importance; dropped Patient ID as an identifier |
| 🧠 4. Model building | Compared a baseline, logistic regression, decision tree and random forest using 5-fold stratified cross-validation, then tuned with grid search |
| ✅ 5. Evaluation | Tested the final decision tree once on unseen data, examined the decision threshold and checked for overfitting |

## 🏆 Results

| Model | Cross-validated ROC-AUC |
|---|---|
| Baseline (always predicts "No") | 0.500 |
| Logistic Regression | 0.494 |
| Decision Tree | 0.514 |
| Random Forest | 0.512 |

Final decision tree on the test set: ROC-AUC 0.513, recall 0.549, precision 0.295, accuracy 0.492.

## 💡 What I Learned

- **Accuracy can mislead.** Always predicting "No" is right about 71% of the time, so accuracy alone says little when classes are imbalanced.
- **Overfitting is easy to miss.** The tree scored 0.670 ROC-AUC on training data but only 0.513 on unseen data.
- **Statistical significance is not the same as usefulness.** No feature showed a meaningful effect size.
- **Avoid data leakage.** The data was split before scaling, and the test set was used only once at the end.
- **A weak result honestly reported is still a valid result.**

## ⚠️ Limitations and Next Steps

- The dataset has only eight basic fields. Diagnosis type, medications, discharge plans and follow-up care are missing.
- The data may be synthetic, which could explain the lack of signal.
- Next steps: add richer clinical features and compare against a simple benchmark such as the LACE index.

## 📁 Repository Contents

- `Legodi_L_Readmission_Notebook.ipynb`: full code, run top to bottom
- `README.md`: this file

## 👩🏾‍💻 Author

Lerato Legodi
Aspiring data analyst, transitioning from municipal finance
GitHub: [LeratoNope](https://github.com/LeratoNope)
