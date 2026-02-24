# 📊 Decision Tree Classifier – Bank Marketing Dataset

## 🏢 Internship
This project is completed as part of the **SkillCraft Technology Data Science Internship – Task 03**.

---

## 🎯 Objective
To build a **Decision Tree Classifier** that predicts whether a customer will subscribe to a term deposit based on demographic and behavioral data.

---

## 📂 Dataset
The dataset used is the **Bank Marketing Dataset** from the UCI Machine Learning Repository.

It contains customer information such as:
- Age
- Job
- Marital Status
- Education
- Balance
- Loan Details
- Contact Information
- Campaign Data
- Target Variable (`y`) – Subscription (Yes/No)

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## ⚙️ Steps Performed

1. Data Loading & Exploration
2. Data Preprocessing (Label Encoding for categorical features)
3. Train-Test Split (80% Training, 20% Testing)
4. Model Building using Decision Tree Classifier
5. Model Evaluation using:
   - Accuracy Score
   - Classification Report
   - Confusion Matrix
6. Decision Tree Visualization

---

## 📈 Model Performance

- Achieved approximately **85% – 90% accuracy**
- Evaluated using confusion matrix and precision-recall metrics.

---

## 📊 Key Insights

- Decision Trees help interpret feature importance.
- Customer campaign-related features significantly influence subscription prediction.
- Model performance can be improved further using hyperparameter tuning.

---

## 🚀 How to Run the Project

1. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn