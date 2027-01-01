# Week 4 – Electric Vehicle Price Prediction Using Ridge Regression

## 1. Project Overview

This project implements **Ridge Regression**, a regularized machine learning algorithm, to predict Electric Vehicle (EV) prices using vehicle specifications.

The model learns the relationship between EV features and their prices while applying L2 regularization to reduce overfitting.

## 2. Objective

- Understand and implement Ridge Regression.
- Predict electric vehicle prices using machine learning.
- Apply feature scaling and regularization.
- Compare different Alpha values.
- Evaluate model performance using regression metrics.

## 3. Dataset Details

**Dataset:** EV Car India Dataset

**File:** `ev_car_India_dataset.csv`

The dataset contains 26 records and 6 columns.

| Column | Description |
|---|---|
| Brand | Electric vehicle brand |
| Model | Vehicle model |
| Price | Vehicle price (Target Variable) |
| Range | Driving range |
| Power | Vehicle power |
| Battery | Battery capacity |

## 4. Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 5. Project Workflow

1. Import required Python libraries.
2. Load the EV dataset.
3. Perform data exploration and statistical analysis.
4. Check missing values and duplicate records.
5. Convert categorical variables using One-Hot Encoding.
6. Separate input features and target variable.
7. Split the dataset into training and testing sets.
8. Apply StandardScaler for feature scaling.
9. Train the Ridge Regression model.
10. Predict electric vehicle prices.
11. Evaluate model performance.
12. Compare different Alpha values.
13. Visualize the relationship between Alpha and evaluation metrics.

## 6. Model Implementation

**Algorithm:** Ridge Regression

Ridge Regression uses L2 regularization to reduce the impact of large model coefficients.

**Initial Alpha Value:** 1.0

Different Alpha values tested:

`0.01, 0.1, 1, 10, 100`

## 7. Model Evaluation

The following evaluation metrics are used:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

The notebook also compares model performance across different Alpha values.

## 8. Alpha Comparison Results

| Alpha | MAE | R² Score |
|---:|---:|---:|
| 0.01 | 11.3233 | 0.574453 |
| 0.1 | 11.3096 | 0.574469 |
| 1 | 11.1864 | 0.574011 |
| 10 | 11.2952 | 0.551350 |
| 100 | 16.3202 | 0.321174 |

**Observation:**

Alpha = 1 gives the lowest MAE among the tested values, while Alpha = 0.1 gives the highest R² score.

## 9. Visualizations

The project includes:

- Alpha vs R² Score
- Alpha vs RMSE
- Alpha vs MAE

These visualizations help understand how regularization affects model performance.

## 10. Conclusion

This project demonstrates how Ridge Regression can be used to predict electric vehicle prices based on vehicle specifications.

By experimenting with different Alpha values, the project explores the effect of regularization on prediction performance.

It also provides practical experience in data preprocessing, feature scaling, model training, evaluation, and visualization.

## 11. Files in This Repository

- `Ridge_Regresion.ipynb` – Jupyter Notebook containing the complete implementation.
- `ev_car_India_dataset.csv` – Dataset used for model training and testing.
- `README.md` – Project documentation.

---

**Project:** Week 4 – Ridge Regression

**Domain:** Machine Learning
