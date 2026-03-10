# Diabetes Prediction and Analysis

## Project Overview

This project analyzes the Pima Indians Diabetes Dataset and builds machine learning models to predict whether a patient has diabetes.

The project demonstrates an end-to-end data analysis workflow including:

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization
* Machine learning model training
* Model comparison and evaluation
* Diabetes prediction system

The objective is to identify key health indicators that contribute to diabetes and evaluate different machine learning models.

---

## Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

## Dataset Information

The dataset contains **768 patient records** with **8 medical predictor variables**.

Features used in the dataset:

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

Target Variable:

Outcome

* 0 → No Diabetes
* 1 → Diabetes

---

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand patterns and relationships between variables.

Visualizations created in the project include:

* Outcome distribution
* Age distribution
* BMI distribution
* Glucose vs Outcome
* Correlation heatmap
* Scatter plots and box plots

### Key Observations

* Higher **glucose levels** significantly increase diabetes risk.
* Higher **BMI values** are commonly observed among diabetic patients.
* **Age** shows moderate correlation with diabetes occurrence.

---

## Machine Learning Models

The following machine learning models were trained and evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* K-Nearest Neighbors (KNN)

Models were evaluated using:

* Accuracy score
* Confusion matrix
* ROC Curve

---

## Model Performance

| Model                     | Accuracy |
| ------------------------- | -------- |
| Logistic Regression       | 0.753    |
| Decision Tree             | 0.747    |
| Random Forest             | 0.721    |
| K-Nearest Neighbors (KNN) | 0.695    |

### Model Insights

* **Logistic Regression achieved the highest accuracy (75.3%)**, making it the best-performing model for this dataset.
* Decision Tree also performed well with **74.7% accuracy**.
* Random Forest achieved **72.1% accuracy**.
* K-Nearest Neighbors showed the lowest performance with **69.5% accuracy**.

---

## Feature Importance

Feature analysis indicates that the following variables have strong influence on diabetes prediction:

1. Glucose
2. BMI
3. Age

These factors play an important role in identifying diabetes risk.

---

## ROC Curve Analysis

ROC curves were used to evaluate the classification performance of the models.

The **Area Under the Curve (AUC)** measures the model’s ability to distinguish between diabetic and non-diabetic patients.

---

## Prediction System

A simple prediction function was implemented using the trained model.

The system accepts patient health metrics as input and predicts whether the patient is diabetic or not.

Example input:

Pregnancies = 2
Glucose = 120
BloodPressure = 70
SkinThickness = 20
Insulin = 79
BMI = 25
DiabetesPedigreeFunction = 0.5
Age = 30

The model outputs whether the patient is **diabetic or non-diabetic**.

---

## Future Improvements

Possible improvements include:

* Handling zero values in medical features
* Hyperparameter tuning
* Testing additional machine learning models
* Creating an interactive dashboard
* Deploying the model as a web application

---

## Project Outcome

This project demonstrates practical skills in:

* Data cleaning
* Exploratory Data Analysis
* Data visualization
* Machine learning model development
* Model evaluation and comparison

---

## Author
Chinmayee y 

Data Analyst
