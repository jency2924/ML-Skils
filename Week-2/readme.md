# Customer Churn Prediction Using Logistic Regression

## Week 2 – Machine Learning

### Project Overview
This project focuses on predicting customer churn using the Logistic Regression algorithm. It analyzes customer information to predict whether a customer will leave the company (Churn) or continue using its services.

### Objective
To implement Logistic Regression using Python and predict customer churn based on customer usage and service-related features.

### Dataset Details
- **Dataset Name:** Telco Customer Churn
- **Dataset File:** WA_Fn-UseC_-Telco-Customer-Churn.csv
- **Dataset Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

### Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

### Input Features
The following features are used to predict customer churn:

- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService

### Target Variable
- **Churn:** Yes or No

### Project Implementation

1. Loaded the Telco Customer Churn dataset using Pandas.
2. Displayed the first five records.
3. Selected relevant input features.
4. Selected Churn as the target variable.
5. Checked and handled missing values.
6. Converted categorical features into numerical values using encoding.
7. Split the dataset into 80% training data and 20% testing data.
8. Trained the Logistic Regression model.
9. Predicted customer churn values.
10. Evaluated the model using accuracy score.

### Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning classification algorithm used to predict categorical outcomes. In this project, it predicts whether a customer will churn or stay.

### Data Preprocessing
- Missing value handling
- Categorical data encoding
- Feature selection
- Train-test splitting

### Model Evaluation
The model performance is evaluated using Accuracy Score.

**Accuracy Formula:**

Accuracy = (Correct Predictions / Total Predictions) × 100

### Expected Outcomes
- Understanding customer churn behaviour.
- Predicting whether customers will leave or stay.
- Evaluating the Logistic Regression model.
- Learning data preprocessing and classification techniques.

### Conclusion
This project demonstrates the implementation of Logistic Regression for customer churn prediction. It provides practical experience in data preprocessing, feature selection, model training, prediction, and evaluation using Python.

### Author
**Maria Jency**

**GitHub Repository:** https://github.com/jency2924/ML-Skill
