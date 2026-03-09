# Predicting University Dropout Risk with Machine Learning

This project predicts the risk of university student dropout using demographic, academic, financial, and macroeconomic indicators.  
Two classification models — **Logistic Regression** and **Decision Tree** — are trained and compared to identify the most effective approach for predicting student dropout.

The goal is to identify students at risk of leaving university early so that institutions can implement targeted interventions to improve student retention.

---

# Dataset

Source: Kaggle – *Predict students' dropout and academic success*

Dataset characteristics:
- 4,424 students
- 34 features
- Target variable: student status

Binary target definition used in this project:

- **1 = Dropout**
- **0 = Enrolled / Graduate**

Features include:

- Demographic variables (gender, age, nationality, marital status)
- Academic performance (semester grades, approved courses)
- Financial indicators (tuition fees status, scholarship)
- Macroeconomic indicators (GDP, inflation, unemployment rate)

---

# Methodology

## Data Preparation
- Binary target variable created from the original student status
- Stratified **80/20 train-test split**
- Preprocessing pipeline implemented with `scikit-learn`

## Preprocessing
Numeric features:
- Median imputation
- Standard scaling (Logistic Regression)

Categorical features:
- Most frequent imputation
- One-hot encoding

## Models
Two classification models were implemented:

1. Logistic Regression
2. Decision Tree

Decision Tree parameters:
max_depth = 10
min_samples_split = 50
min_samples_leaf = 25


---

# Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve

### Performance Comparison

| Model | Accuracy | ROC-AUC | Precision | Recall | F1 |
|------|------|------|------|------|------|
| Logistic Regression | 0.8802 | 0.9069 | 0.8740 | 0.7324 | 0.7969 |
| Decision Tree | 0.8633 | 0.8971 | 0.8327 | 0.7183 | 0.7692 |

**Logistic Regression achieved slightly better overall performance.**

---

# Key Findings

The most influential predictors of student dropout include:

- Tuition fees status
- Academic performance in the second semester
- Scholarship holder status
- Academic performance in the first semester
- Age at enrollment

Financial stability and strong academic performance significantly reduce dropout risk.

---

# Practical Implications

Universities can use predictive models like this to:

- Identify at-risk students early
- Provide targeted academic support
- Monitor tuition payment issues
- Expand financial assistance programs

Early intervention based on these indicators may significantly reduce dropout rates.

---

# Tools & Libraries

Python

Main libraries used:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

---

# Author

Master's student in Advanced Analytics – Big Data  
SGH Warsaw School of Economics
