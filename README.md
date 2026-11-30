# Obesity Level Estimation — ML Semester Project

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-11557C?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-00C851?style=for-the-badge)
![University](https://img.shields.io/badge/UOL-Fall%202026-8B0000?style=for-the-badge)

**Course:** Introduction to Machine Learning | Fall 2026  
**University:** University of Lahore  
**Group Members:**
- Naeem Akmal ([@NaeemAkmal](https://github.com/NaeemAkmal))
- Muhaimin Azeem ([@muhaiminazeem](https://github.com/muhaiminazeem))
- Rana Fahad Ahmad ([@70147153-fahad](https://github.com/70147153-fahad))

**Dataset:** UCI Estimation of Obesity Levels (2,111 rows, 16 features)  
**Task:** Multi-class classification (7 obesity levels)  
**Best Model:** Gradient Boosting — highest Macro F1 & ROC-AUC

---

## Project Structure

| File | Member | Description |
|------|--------|-------------|
| `part1/part1_naeem.ipynb` | Naeem Akmal | Data loading, EDA, class distribution |
| `part1/part2_muhaimin.ipynb` | Muhaimin Azeem | Boxplots, correlation heatmap, outlier analysis |
| `part1/part3_ranafahad.ipynb` | Rana Fahad | BMI engineering, pipeline, train/test split, save to Drive |
| `part2/part2_naeem.ipynb` | Naeem Akmal | Gaussian Naive Bayes + manual Information Gain |
| `part2/part2_muhaimin.ipynb` | Muhaimin Azeem | Decision Tree + manual Gini impurity + feature importance |
| `part2/part2_ranafahad.ipynb` | Rana Fahad | 5-fold CV, ROC-AUC, model comparison |
| `part3/part3_naeem.ipynb` | Naeem Akmal | Random Forest + GridSearchCV tuning |
| `part3/part3_muhaimin.ipynb` | Muhaimin Azeem | Gradient Boosting + RandomizedSearchCV |
| `part3/part3_ranafahad.ipynb` | Rana Fahad | Full 4-model comparison + ensemble analysis |
| `part4/part4_naeem.ipynb` | Naeem Akmal | MLP Neural Network + GridSearchCV |
| `part4/part4_muhaimin.ipynb` | Muhaimin Azeem | PCA dimensionality reduction + K-Means clustering |
| `part4/part4_ranafahad.ipynb` | Rana Fahad | 5-model final comparison + project conclusion |
| `part5/part5_final_summary.ipynb` | All Members | Full project summary, viva Q&A, final metrics |

---

## Results Summary

| Model | Test Accuracy | Macro F1 | ROC-AUC |
|-------|:-------------:|:--------:|:-------:|
| Naive Bayes | ~0.80 | ~0.78 | ~0.95 |
| Decision Tree | ~0.92 | ~0.91 | ~0.98 |
| Random Forest | ~0.95 | ~0.94 | ~0.99 |
| **Gradient Boosting** | **~0.96** | **~0.95** | **~0.99** |
| Neural Network (MLP) | ~0.94 | ~0.93 | ~0.99 |

---

## Key Findings

- **BMI, Weight, and Height** are the dominant predictive features across all models
- **Ensemble methods** substantially outperform single classifiers on this dataset
- **Middle obesity classes** (Normal Weight, Overweight Level I & II) are hardest to classify due to feature overlap
- **PCA** shows 95% variance captured in ~15–18 components out of 32
- **K-Means (K=7)** confirms natural cluster structure aligned with true obesity labels

---

## Progress

- [x] Part 1 — Data Preparation & Pipeline
- [x] Part 2 — Supervised Learning Baseline
- [x] Part 3 — Ensembles & Hyperparameter Optimisation
- [x] Part 4 — Neural Network & Unsupervised Learning
- [x] Part 5 — Final Integration & Viva
