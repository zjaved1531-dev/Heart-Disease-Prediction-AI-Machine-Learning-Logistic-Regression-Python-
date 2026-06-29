# ❤️ Heart Disease Prediction & Analysis using Python

## 📌 Overview

This project focuses on predicting the presence of heart disease using **Machine Learning techniques**. By analyzing medical data, the model identifies patterns and helps determine whether a patient is likely to have heart disease.

The project uses **Logistic Regression**, a powerful algorithm for binary classification problems, to achieve accurate predictions.

---

## 🎯 Objectives

* Understand dataset structure and features
* Perform **data cleaning & preprocessing**
* Conduct **Exploratory Data Analysis (EDA)**
* Visualize patterns using graphs
* Build and train a Machine Learning model
* Evaluate model performance using standard metrics

---

## 📂 Dataset

* **Source:** UCI Heart Disease Dataset
* **Total Records:** 920 patients
* **Target Variable:** `num`

  * `0` → No Heart Disease
  * `1` → Heart Disease

### 🧾 Features

* Age
* Gender
* Chest Pain Type
* Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* ECG Results
* Max Heart Rate
* Exercise-induced Angina
* ST Depression (Oldpeak)
* Slope
* Number of Major Vessels
* Thalassemia

---

## 🛠️ Tools & Technologies

* **Python**
* **Jupyter Notebook**
* **Pandas** (Data manipulation)
* **NumPy** (Numerical computations)
* **Matplotlib** (Basic visualization)
* **Seaborn** (Advanced visualization)
* **Scikit-learn** (Machine Learning)

---

## 🧹 Data Preprocessing

* Handled missing values (mean/mode)
* Removed duplicate records
* Converted multi-class target into **binary classification**
* Applied **One-Hot Encoding**
* Performed **Feature Scaling (StandardScaler)**

---

## 📊 Data Visualization

The following visualizations were used:

* 📉 **Histogram** → Feature distributions
* 📊 **Count Plot** → Disease vs No disease
* 🔥 **Heatmap** → Feature correlations
* ✅ **Confusion Matrix** → Model performance

---

## 🤖 Machine Learning Model

* **Algorithm:** Logistic Regression
* **Features (X):** All input variables
* **Target (y):** Heart disease (0 or 1)

### 🔀 Data Split

* 80% Training
* 20% Testing

---

## 📈 Model Evaluation

### ✅ Accuracy

* **85.3%**

### 📊 Confusion Matrix

|            | Predicted No | Predicted Yes |
| ---------- | ------------ | ------------- |
| Actual No  | 62           | 13            |
| Actual Yes | 14           | 95            |

### 📋 Metrics

* **Precision** → Accuracy of positive predictions
* **Recall** → Ability to find all positives
* **F1-Score** → Balance between precision & recall

---

## 🧠 Conclusion

This project successfully demonstrates how Machine Learning can be used for **heart disease prediction**.

* Logistic Regression performed well (~85% accuracy)
* Data preprocessing & visualization played a key role
* Model can be improved with:

  * Advanced algorithms (Random Forest, SVM, etc.)
  * Larger datasets

---

## 🚀 Future Improvements

* Try advanced ML models
* Hyperparameter tuning
* Deploy as a web app
* Real-time prediction system

---

## 👨‍💻 Authors

* **Zain Javed**
* **Romaisa Malik**

---

COMSATS University Islamabad

---

## ⭐ If you like this project

Give it a star on GitHub and share it 🚀
