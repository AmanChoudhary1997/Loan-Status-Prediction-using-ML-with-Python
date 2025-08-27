# Loan Status Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-SVM-orange)
![License](https://img.shields.io/badge/License-MIT-green)

![Image](https://github.com/user-attachments/assets/39e87310-4aee-4826-8922-ffcd5715d85d)

---

## 📌 **Project Overview**
The **Loan Status Prediction** project predicts whether an applicant is eligible for a loan based on their personal and financial details. The model is built using **Support Vector Machine (SVM)**, a popular supervised machine learning algorithm.  

The project includes:
- **Data Preprocessing**
- **Exploratory Data Analysis (EDA)**
- **Feature Encoding**
- **Model Training & Evaluation**
- **Predictive System for Real-Time Loan Eligibility Check**

---

## ✅ **Features**
- Handles **missing values** and performs data cleaning.
- Encodes **categorical variables** to numerical values.
- Visualizes important relationships using **Seaborn**.
- Splits data into **training and test sets**.
- Trains **SVM Classifier** and evaluates with accuracy score.
- Implements a **custom prediction system**.

---

## 📂 **Dataset Information**
The dataset contains the following columns:

| Feature            | Description                               |
|--------------------|-------------------------------------------|
| Loan_ID           | Unique Loan ID                            |
| Gender            | Applicant's Gender (Male/Female)          |
| Married           | Marital Status                            |
| Dependents        | Number of Dependents                      |
| Education         | Education Status                          |
| Self_Employed     | Self Employed (Yes/No)                   |
| ApplicantIncome   | Applicant's Income                        |
| CoapplicantIncome | Co-applicant's Income                     |
| LoanAmount        | Loan Amount                               |
| Loan_Amount_Term  | Term of Loan                              |
| Credit_History    | Credit History                            |
| Property_Area     | Property Area (Urban/Semiurban/Rural)     |
| Loan_Status       | Loan Approval Status (Y/N)               |

---

## ⚙️ **Technologies Used**
- **Programming Language:** Python
- **Libraries:**  
  - `numpy`  
  - `pandas`  
  - `seaborn`  
  - `scikit-learn`

---

## 🛠 **Steps in the Project**
1. **Data Collection & Preprocessing**
    - Load dataset using `pandas`.
    - Handle missing values.
    - Perform **Label Encoding** for categorical variables.

2. **Exploratory Data Analysis (EDA)**
    - Visualize data distributions and relationships using **Seaborn**.
    - Analyze key factors affecting loan status.

3. **Feature Engineering**
    - Replace `3+` dependents with `4`.
    - Convert all categorical values to numeric.

4. **Model Building**
    - Split dataset into **train** and **test sets** using `train_test_split`.
    - Train **SVM classifier** with linear kernel.

5. **Model Evaluation**
    - Calculate **accuracy score** for both train and test sets.

6. **Prediction System**
    - Predict eligibility for new user input.

---
![Image](https://github.com/user-attachments/assets/2d1d8e2d-f7db-4fba-827b-832f4b0cf8d5)

## 📊 **Model Performance**
- **Training Accuracy:** ~ Depends on dataset  
- **Testing Accuracy:** ~ Depends on dataset  

---
