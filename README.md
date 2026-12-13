# IT365 Mini Project: Generative AI Use, Study Behavior, and Exam Performance

**Author:** MOLINA, JOHN DEVINREY A.  
**Course & Section:** IT365 - G1 (Quantitative Methods / Data Analytics)  
**Random Seed (Workstation Number):** `42`

## Project Overview

This repository contains my linear and multiple regression mini project investigating the research question:

> *Are students' generative-AI study habits and confidence levels linearly associated with their midterm exam performance?*

Using a reproducible random sample of **30 students** drawn without replacement (`random_state=42`) from the 305-student *Survey on Generative AI Use, Learning Confidence, & Academic Performance* dataset (`record_data.xlsx`, collected November 6–18, 2026), the analysis walks through data validation, exploratory data analysis, simple and multiple linear regression modeling, assumption diagnostics, and 5-fold cross-validation.

## Files in This Repository

### 1. `Molina_LinearRegression.ipynb`
The completed, end-to-end Jupyter Notebook covering **Parts A through H**:
- **Part A – Setup & Personal Sampling:** Draws the reproducible 30-student sample (`WORKSTATION_NUMBER = 42`) and imports the required Python libraries.
- **Part B – Data Preparation:** Verifies column names and pre-encoded Likert variables (`1–5`), creates dummy indicators for `ai_purpose` (reference group: `practice`), builds a composite `confidence` variable (Cronbach's $\alpha = 0.7559$), and validates missing values, duplicates, and numeric ranges (all 30 rows retained).
- **Part C – Exploratory Data Analysis (EDA):** Summarizes distributions, visualizes `midterm` scores and AI-use frequency levels, and compares Pearson and Spearman correlations with scatterplots.
- **Part D – Simple Linear Regression:** Fits and compares Model 1 (`midterm ~ ai_freq_n`) and Model 2 (`midterm ~ prelim`), including 95% slope confidence intervals, $R^2$, MAE, and RMSE.
- **Part E – Multiple Linear Regression:** Fits Model 3 (AI study behaviors), Model 4 (AI behaviors + `confidence` + `prelim`), and Model 5 (Model 4 + `ai_purpose` dummies), checks multicollinearity via VIF, computes standardized coefficients, and compares all five models by Adjusted $R^2$, RMSE, and AIC.
- **Part F – Regression Diagnostics:** Evaluates Model 4 with residual plots (Residuals vs. Fitted, Histogram, Normal Q–Q), formal tests (Shapiro–Wilk, Breusch–Pagan, Durbin–Watson), and influence checks (Cook's distance, leverage, studentized residuals, and sensitivity refit).
- **Part G – Model Validation & Prediction:** Runs 5-fold cross-validation (`KFold`, `random_state=42`) comparing Model 2 and Model 4, and generates an in-range prediction with a 95% confidence interval and 95% prediction interval.
- **Part H – Conclusions, Limitations & Export:** Summarizes key findings, discusses study limitations, saves `Molina_Dataset.csv`, and lists references.

### 2. `Molina_Dataset.csv`
The cleaned and encoded personal sample exported from Part H.3 (**30 rows × 23 columns**, 0 missing values, 0 duplicates):
- **Original 19 columns:** `id`, `section`, `ai_freq`, `ai_freq_n`, `ai_purpose`, `ai_explain`, `ai_explain_n`, `ai_verify`, `ai_verify_n`, `try_first`, `try_first_n`, `conf_concepts`, `conf_solve`, `conf_assess`, `attendance`, `class_standing`, `prelim`, `midterm`, `grade`.
- **Engineered 4 columns:**
  - `ai_purpose_solve`, `ai_purpose_summarize`, `ai_purpose_understand` — binary (0/1) dummy variables for `ai_purpose` with `practice` as the reference category.
  - `confidence` — mean of `conf_concepts`, `conf_solve`, and `conf_assess` (scale 0–10).

*(Note: `grade` and `id` are retained in the CSV for completeness but excluded as predictors in all regression models.)*

## Summary of Key Findings

- **Simple Regression:** AI-use frequency alone (`ai_freq_n`) showed almost no linear association with midterm scores ($r = 0.106$, $R^2 = 0.0113$, $p = 0.576$), whereas prior exam performance (`prelim`) showed a moderately strong positive association ($r = 0.639$, $R^2 = 0.4086$, $p = 0.00014$).
- **Preferred Model (Model 4):**
  $$\widehat{\text{midterm}} = -57.19 + 3.99(\text{ai\_freq\_n}) + 5.68(\text{ai\_verify\_n}) - 3.42(\text{try\_first\_n}) + 4.26(\text{confidence}) + 0.90(\text{prelim})$$
  - Overall fit: $R^2 = 0.5694$, **Adjusted $R^2 = 0.4797$**, **AIC = 261.63**, RMSE = 15.51 points ($F = 6.35$, $p = 0.00069$).
  - Only `prelim` was individually significant at $\alpha = 0.05$ ($p = 0.0008$, standardized $\beta^* = +0.571$).
- **Diagnostics & Validation:** No multicollinearity (all VIFs = 1.15–1.35) and non-significant Shapiro–Wilk ($p = 0.380$), Breusch–Pagan ($p = 0.863$), and Durbin–Watson ($2.17$) checks. However, 5-fold cross-validation dropped to a mean $R^2 = 0.091$ (mean RMSE = 17.67 points), showing overfitting at $n = 30$ and confirming the model should not be used to predict individual students' scores.
- **Takeaway:** Prior exam performance (`prelim`), rather than generative-AI usage frequency or self-reported confidence, was the clearest linear correlate of midterm scores in this sample. Because the data are observational and small-sample, these results do not establish causation.

## Tools & Reproducibility

- **Language & Libraries:** Python 3, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`.
- **Re-running the Notebook:** All outputs and charts are already saved inside `Molina_LinearRegression.ipynb`. To re-run from Part A, place the course-provided `record_data.xlsx` in the same directory as the notebook and run **Kernel → Restart & Run All** (keeping `WORKSTATION_NUMBER = 42`).
