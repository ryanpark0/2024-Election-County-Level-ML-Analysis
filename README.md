# 2024 U.S. Election: County-Level Machine Learning Analysis

**Course:** PSTAT 131 — Statistical Machine Learning, UC Santa Barbara  
**Author:** Ryan Park  
**Date:** June 2026

---

## Overview

This project applies machine learning classification methods to predict county-level voting outcomes in the 2024 U.S. Presidential Election using census demographic data. The goal is to identify which socioeconomic and demographic factors most strongly predict how a county votes, and to evaluate the performance of five different classification models on this task.

---

## Research Questions

- Can county-level demographic and socioeconomic data accurately predict voting outcomes in the 2024 U.S. Presidential Election?
- Which classification model performs best on this prediction task?
- What are the strongest demographic and socioeconomic predictors of county-level voting behavior?

---

## Methods

The analysis covers **3,000+ U.S. counties** and includes the following steps:

**Exploratory Data Analysis**
- Distribution analysis and correlation exploration of census features
- Visualization of geographic and demographic voting patterns

**Dimensionality Reduction & Clustering**
- Principal Component Analysis (PCA) to reduce feature space
- Hierarchical clustering to identify natural groupings among counties

**Classification Models**
Five models were built and compared:

| Model | Description |
|-------|-------------|
| Decision Tree | Interpretable rule-based classifier |
| Logistic Regression | Baseline linear classifier |
| LASSO | Regularized logistic regression with feature selection |
| Random Forest | Ensemble method; best overall performer |
| K-Nearest Neighbors (KNN) | Distance-based non-parametric classifier |

**Evaluation Metrics:** Accuracy, confusion matrix, ROC curve, cross-validation

---

## Key Results

- **Random Forest achieved 89% test accuracy**, the highest of all models evaluated
- Racial composition, median income, and urbanization were identified as the strongest predictors of county-level voting behavior
- PCA and clustering revealed distinct demographic profiles that closely align with political geography

---

## Files

| File | Description |
|------|-------------|
| `final_project.html` | Full rendered analysis with code, visualizations, and results |
| `final_project.Rmd` | R Markdown source file |

> **Note:** GitHub cannot render large HTML files inline. To view the full analysis, download `final_project.html` and open it in your browser, or enable GitHub Pages for this repository.

---

## Tools & Libraries

- **Language:** R
- **Libraries:** `tidyverse`, `ggplot2`, `glmnet`, `randomForest`, `tree`, `class`, `ROCR`, `factoextra`
- **Methods:** PCA, Hierarchical Clustering, Decision Trees, Logistic Regression, LASSO, Random Forest, KNN
