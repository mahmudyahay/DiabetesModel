<<<<<<< HEAD
=======
# DiabetesModel
This project uses machine learning and the Pima Indians Diabetes dataset to predict diabetes risk. It includes data analysis, preprocessing, SVM model training, and evaluation using performance metrics such as accuracy, precision, recall, and confusion matrix.

>>>>>>> 5a027388dde45cce39ebb103ea3cf6e7f9e75375
# Diabetes Prediction Project

## Overview

This project uses the Pima Indians Diabetes dataset to build a machine learning model that predicts whether a patient is likely to have diabetes based on diagnostic and medical measurements.

The goal of the project is to assist in early diabetes prediction using machine learning techniques and proper preprocessing methods.

---

## Dataset Information

Dataset: Pima Indians Diabetes Dataset

Total records: 768

Features: 8 input variables + 1 target variable

Target Variable:

* 0 → Non-diabetic
* 1 → Diabetic

### Features

* **Pregnancies:** Number of times pregnant
* **Glucose:** Plasma glucose concentration
* **BloodPressure:** Diastolic blood pressure (mm Hg)
* **SkinThickness:** Triceps skin fold thickness (mm)
* **Insulin:** 2-hour serum insulin (mu U/ml)
* **BMI:** Body Mass Index
* **DiabetesPedigreeFunction:** Genetic risk score
* **Age:** Age of patient
* **Outcome:** Diabetes prediction result

---

## Exploratory Data Analysis (EDA)

The dataset was explored using:

* Dataset shape
* Information summary
* Statistical description
* Boxplots for outlier detection
* Skewness analysis
* Class distribution analysis

---

## Data Preprocessing

Several preprocessing techniques were applied:

### Handling Invalid Data

Medical features such as:

* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI

contained unrealistic zero values. These were treated as missing values.

### Missing Value Handling

Missing values were replaced using the **median** because medical data often contains skewed distributions and outliers.

### Feature Transformation

Log transformation (`log1p`) was applied to:

* Insulin
* DiabetesPedigreeFunction

to reduce skewness and stabilize distributions.

---

## Data Splitting

The dataset was split into:

* Training data: 80%
* Testing data: 20%

Random state was used to ensure reproducibility.

---

## Model Used

Algorithm:

**Support Vector Machine (SVM)**

Configuration:

* Kernel = RBF
* Class Weight = Balanced
* Probability = True

---

## Model Performance

Training Accuracy:

82.6%

Testing Accuracy:

71.4%

---

## Evaluation Metrics

The model was evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Precision
* Recall

Results showed that:

* The model identifies diabetic patients effectively.
* Recall for diabetic cases is relatively high.
* Some healthy patients may be incorrectly classified as diabetic.

---

## Saved Model

The trained model was saved using Joblib:

`svm_diabetes_model.pkl`

---

## Future Improvements

Possible enhancements include:

* Hyperparameter tuning
* Cross-validation
* Feature engineering
* Class imbalance handling using SMOTE
* Comparing alternative models such as Random Forest and XGBoost

---

## Conclusion

The project demonstrates how machine learning can support medical prediction systems. Although the current model achieved approximately 71% accuracy on unseen data, additional optimization techniques can improve overall performance and reliability.
