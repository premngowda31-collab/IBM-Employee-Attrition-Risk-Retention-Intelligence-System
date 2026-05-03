# 📊 IBM Employee Attrition Risk & Retention Intelligence System

##  Overview

Employee attrition is a critical challenge for organizations, leading to increased recruitment costs, productivity loss, and disruption in team dynamics.

This project presents a **data-driven HR analytics solution** that not only predicts employee attrition but also explains the underlying causes and enables proactive retention strategies.

Built using the **IBM HR Analytics dataset**, this system integrates exploratory data analysis, feature engineering, machine learning, and explainable AI to deliver actionable business insights.

---

## 🎯 Problem Statement

Organizations often struggle to understand:

* Why employees leave
* Which employees are at risk
* What actions can reduce attrition

Traditional HR analysis relies on descriptive reporting, lacking predictive and explainable capabilities.

👉 This project addresses the gap by building a system that:

* Predicts employee attrition
* Identifies key drivers
* Enables targeted retention strategies

---

## 🧠 Solution Approach

The project follows an end-to-end analytical pipeline:

### 📊 1. Exploratory Data Analysis (EDA)

* Identified key patterns across compensation, workload, tenure, and job roles
* Performed multi-dimensional analysis to uncover attrition drivers

---

### ⚙️ 2. Feature Engineering

Developed domain-driven features to enhance predictive power:

* Salary Band (relative compensation levels)
* Promotion Gap (career stagnation indicator)
* Work Pressure Index (overtime × job level)
* Stability Score (tenure vs job level)

---

### 🤖 3. Machine Learning Modeling

Implemented and compared multiple models:

* Logistic Regression
* Random Forest
* Gradient Boosting
* XGBoost
* LightGBM

✔ Used **SMOTE** to handle class imbalance
✔ Evaluated models using **ROC-AUC, Precision-Recall, Confusion Matrix**

---

### 🔍 4. Explainable AI (SHAP)

* Interpreted model predictions using SHAP
* Identified key drivers of attrition:

  * Overtime
  * Monthly Income
  * Tenure
  * Promotion Gap
* Provided both **global and individual-level explanations**

---

### 🚨 5. Risk Segmentation System

Converted predictions into actionable insights:

* 🔴 High Risk
* 🟠 Medium Risk
* 🟢 Low Risk

👉 Enables proactive HR intervention and workforce planning

---

## 📈 Key Insights

* Employees working **overtime** are significantly more likely to leave
* **Lower income groups** show higher attrition rates
* Attrition is highest among employees with **short tenure**
* Lack of **career progression (promotion gap)** strongly impacts retention
* Attrition is driven by a **combination of multiple factors**, not a single variable

---

## 💼 Business Impact

This system enables organizations to:

* Predict employee attrition proactively
* Identify high-risk employees
* Design targeted retention strategies
* Improve workforce stability and reduce costs

---

## 🛠️ Tech Stack

* **Programming:** Python
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn, Plotly
* **Machine Learning:** Scikit-learn, XGBoost, LightGBM
* **Explainability:** SHAP
* **Imbalance Handling:** SMOTE

---

## 🚀 Key Features of the Project

✔ End-to-end ML pipeline
✔ Advanced feature engineering
✔ Multi-model comparison
✔ Explainable AI integration
✔ Risk segmentation framework
✔ Business-driven insights

---

## 📌 Conclusion

This project demonstrates how combining **data analytics, machine learning, and explainable AI** can transform HR data into a powerful decision-support system.

Rather than just predicting attrition, the solution provides **insight, transparency, and actionable strategies**, making it highly relevant for real-world organizational use.

---

## 👨‍💻 Author

**Prem N Gowda**
Data Analytics & Machine Learning Enthusiast

---

## ⭐ If you found this useful

Consider giving this repository a star ⭐
