# Diabetes Prediction Using Machine Learning

## 1. Project Overview

This project focuses on predicting whether a person is likely to have diabetes using machine learning techniques. It uses patient health-related parameters to classify individuals into diabetic and non-diabetic categories.

The project implements the Random Forest Classification algorithm using Python and Scikit-learn in Google Colab.

## 2. Project Objectives

- To analyse patient health data.
- To understand the relationship between medical parameters and diabetes.
- To build a machine learning classification model.
- To predict diabetes using patient health information.
- To evaluate the performance of the trained model.

## 3. Dataset Information

The dataset contains medical and health-related attributes of patients.

The features include:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

**Target Variable:**
- 0 – Non-diabetic
- 1 – Diabetic

## 4. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Machine Learning Algorithm

### Random Forest Classifier

Random Forest is a supervised machine learning algorithm used for classification. It creates multiple Decision Trees and combines their predictions using majority voting.

It is used in this project because it can identify complex patterns in patient health data, reduce overfitting compared to a single Decision Tree, and provide feature importance.

## 6. Project Workflow

1. Importing the required libraries.
2. Loading the diabetes dataset.
3. Exploring and understanding the dataset.
4. Data preprocessing.
5. Splitting the dataset into training and testing sets.
6. Training the Random Forest Classifier.
7. Making predictions.
8. Evaluating model performance.
9. Testing the model with new patient information.

## 7. Model Evaluation

The model is evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

**Model Accuracy:** [Add your actual accuracy here]

## 8. Sample Prediction

The model accepts patient information such as glucose level, blood pressure, BMI and age.

It predicts one of two classes:

- Diabetes Positive
- Diabetes Negative

The model also provides a positive-class probability score.

## 9. How to Run the Project

1. Clone or download this repository.
2. Open the `Diabetes_Prediction_ML.ipynb` notebook.
3. Upload the notebook to Google Colab.
4. Run the cells in sequence.
5. Provide new patient information to test the trained model.

## 10. Project Platform

Developed using Google Colab.

---

**Disclaimer:** This project is developed for educational purposes only. Its predictions should not be considered a substitute for professional medical diagnosis.
