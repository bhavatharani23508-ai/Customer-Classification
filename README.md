# Customer-Classification

## Project Overview

This project focuses on predicting customer churn using Machine Learning. It uses the Telco Customer Churn dataset to classify whether a customer is likely to leave the telecom company or continue using its services.

Logistic Regression is used as the classification algorithm to train the model and predict customer churn based on customer-related information.

## Objectives

- Load and understand the customer churn dataset.
- Select suitable customer features such as tenure and monthly charges.
- Preprocess categorical data.
- Select Churn as the target variable.
- Split the dataset into training and testing sets.
- Train a Logistic Regression model.
- Predict customer churn.
- Evaluate the model using accuracy.

## Dataset

**Dataset Name:** Telco Customer Churn

**Source:** Kaggle

**Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer information such as:

- Customer ID
- Gender
- Senior Citizen
- Tenure
- Monthly Charges
- Total Charges
- Contract
- Internet Service
- Payment Method
- Churn

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Logistic Regression

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification problems. In this project, it is used to predict whether a customer will churn or not.

## Project Workflow

1. Import required libraries.
2. Load the customer dataset.
3. Explore and understand the data.
4. Handle missing values.
5. Preprocess categorical features.
6. Select input features and target variable.
7. Split the dataset into training and testing data.
8. Scale numerical features where appropriate.
9. Train the Logistic Regression model.
10. Predict customer churn.
11. Calculate model accuracy.

## Project Structure

```text
Customer Classification/
│
├── Customer_Classification.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

## Model Evaluation

The trained Logistic Regression model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

These evaluation methods help measure the model's performance in predicting customer churn.
