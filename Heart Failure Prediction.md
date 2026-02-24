


# 🫀 Heart Failure Prediction using SVC

## 📌 Project Overview

This project aims to predict patient mortality (DEATH_EVENT) in heart failure cases using Machine Learning techniques.

The model was trained using clinical features such as age, ejection fraction, serum creatinine, and other medical indicators to classify whether a patient is at risk of death during the follow-up period.

---

## 🎯 Problem Statement

Heart failure is a serious medical condition with high mortality rates.
The objective of this project is to build a classification model that predicts whether a patient will experience a death event based on clinical features.

Target Variable:

* `DEATH_EVENT`

  * 0 → Survived
  * 1 → Died

---

## 📊 Dataset Information

* Number of records: 299 patients
* Number of features: 12 input features
* Target: Binary classification

Key Features:

* Age
* Ejection Fraction
* Serum Creatinine
* Serum Sodium
* Platelets
* Diabetes
* Smoking
* High Blood Pressure

---

## 🔎 Exploratory Data Analysis (EDA)

During analysis, the following insights were observed:

* Lower ejection fraction is strongly associated with higher mortality.
* Higher serum creatinine indicates increased risk.
* Older patients tend to have higher mortality.
* The dataset shows mild class imbalance.

---

## 🛠 Data Preprocessing

* Checked for missing values (none found)
* Feature scaling applied using StandardScaler
* Train/Test split (80/20)
* Log transformation applied on skewed features (if applicable)

---

## 🤖 Model Used

### Support Vector Classifier (SVC)

Why SVC?

* Effective in high-dimensional spaces
* Works well with small-to-medium datasets
* Robust to overfitting when properly tuned

---

## 📈 Model Performance

* Accuracy: **73%**
* Evaluated using:

  * Confusion Matrix
  * Precision
  * Recall
  * F1-Score

---

## 🔬 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Cross-validation
* Testing other models (Random Forest, XGBoost)
* Handling class imbalance using SMOTE
* Model deployment using Flask or FastAPI

---

## 💾 Model Saving

The trained model was saved using joblib for future deployment and reuse.

---

## 🚀 How to Run the Project

1. Clone the repository
2. Install requirements
3. Run the notebook or Python script
4. Load the saved model for prediction

---

## 👨‍💻 Author

Abdelrhman Khalil
Faculty of Computers and Artificial Intelligence
Machine Learning Enthusiast

---

