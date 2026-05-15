# 🏥 Disease Prediction from Medical Data using Machine Learning

> CodeAlpha Machine Learning Internship — Task 2
> Predicting diabetes using Machine Learning models trained on real-world medical data.

---

## 📌 Project Overview

This project focuses on predicting the possibility of diabetes based on patient medical data using Machine Learning classification algorithms.

The complete pipeline includes:

✔ Data preprocessing
✔ Exploratory Data Analysis (EDA)
✔ Feature engineering
✔ Model training
✔ Performance evaluation
✔ Feature importance analysis

The goal of this project is to build intelligent predictive models that can assist in early diabetes detection using clinical and demographic features.

---

## 🎯 Objective

To predict whether a patient is diabetic or non-diabetic using structured medical data.

### ML Problem Type

Binary Classification

* `0` → No Diabetes
* `1` → Diabetic

---

## 📊 Dataset Information

### Dataset

Diabetes Prediction Dataset

### Size

* 100,000 patient records
* 8 input features
* 1 target variable

### Features Used

* Gender
* Age
* Hypertension
* Heart Disease
* Smoking History
* BMI
* HbA1c Level
* Blood Glucose Level

### Target Variable

* Diabetes

---

## 🛠️ Technologies & Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## ⚙️ Machine Learning Algorithms Used

The following classification algorithms were implemented and compared:

| Algorithm                    | Purpose                      |
| ---------------------------- | ---------------------------- |
| Logistic Regression          | Baseline linear classifier   |
| Random Forest                | Ensemble learning model      |
| Support Vector Machine (SVM) | Non-linear classification    |
| XGBoost                      | Gradient boosting classifier |

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed before model training:

* Removed duplicate records
* Encoded categorical variables
* Applied feature scaling using StandardScaler
* Performed stratified train-test split
* Prepared clean feature and target datasets

---

## 📈 Exploratory Data Analysis (EDA)

Several visualizations and analyses were performed to understand the dataset:

* Diabetes class distribution
* Age, BMI, and blood glucose analysis
* HbA1c level distribution
* Correlation heatmap
* Hypertension & heart disease risk analysis

### Key Insights

* Diabetic patients generally had higher HbA1c and blood glucose levels.
* Patients with hypertension and heart disease showed higher diabetes risk.
* HbA1c level was one of the strongest predictors of diabetes.

---

## 📊 Model Performance Comparison

| Model               | Accuracy | F1-Score | ROC-AUC |
| ------------------- | -------- | -------- | ------- |
| Logistic Regression | 95.93%   | 73.35%   | 95.99%  |
| Random Forest       | 96.98%   | 80.16%   | 96.08%  |
| SVM                 | 96.27%   | 73.70%   | 92.73%  |
| XGBoost             | 97.06%   | 80.74%   | 97.58%  |

---

## 🏆 Best Performing Model

### ✅ XGBoost Classifier

The XGBoost model achieved the best overall performance with:

* Accuracy: 97.06%
* F1-Score: 80.74%
* ROC-AUC: 97.58%

This model provided the best balance between precision and recall for the imbalanced dataset.

---

## 📉 Visualizations Included

The notebook contains multiple visualizations including:

* Bar charts
* Pie charts
* Box plots
* KDE plots
* Correlation heatmaps
* Confusion matrices
* ROC curves
* Feature importance plots

---

## 🔍 Feature Importance Analysis

Feature importance analysis showed that the following features had the highest impact on diabetes prediction:

1. HbA1c Level
2. Blood Glucose Level
3. Age
4. BMI

These findings are also consistent with real-world clinical understanding of diabetes.

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone <your-github-repo-link>
```

### 2️⃣ Install Required Libraries

```bash
pip install -r requirements.txt
```

### 3️⃣ Open the Jupyter Notebook

```bash
jupyter notebook
```

### 4️⃣ Run All Cells

Execute the notebook step by step to reproduce the complete workflow and results.

---

## 📂 Project Structure

```text
CodeAlpha_DiseasePrediction/
│
├── Disease_Prediction_from_Medical_Data.ipynb
├── README.md
├── requirements.txt
├── screenshots/
└── dataset/
```

---

## 🌟 Project Highlights

✔ Real-world healthcare dataset
✔ End-to-end Machine Learning workflow
✔ Multiple model comparison
✔ Detailed EDA and visualization
✔ Performance evaluation using multiple metrics
✔ Feature importance interpretation

---

## 📌 Internship Information

This project was completed as part of the Machine Learning Internship at [CodeAlpha](https://www.codealpha.tech?utm_source=chatgpt.com).

---

## 👩‍💻 Author

Raina
BSEE Student | Machine Learning Enthusiast

---

## ⭐ Repository Support

If you found this project useful, feel free to star the repository and connect with me on LinkedIn.
