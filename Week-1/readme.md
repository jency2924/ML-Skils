# Week 1 – Sales Prediction Using Linear Regression

## Project Overview
This project focuses on predicting sales using a Machine Learning algorithm called Linear Regression. The Sample Superstore dataset is used to train and test the model.

## Objective
To build a Linear Regression model that predicts sales based on the following input features:
- Quantity
- Discount

The target variable is Sales.

## Dataset Description
- Dataset Name: Sample Superstore
- Total Records: 9,994
- Total Columns: 21
- File Name: Sample - Superstore.csv
- Data Format: CSV

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Tasks Performed

1. **Load the Dataset:** Imported the Superstore dataset using Pandas.
2. **Explore the Dataset:** Displayed the first five records and examined the dataset shape, column names, and data types.
3. **Select Input Features:** Selected Quantity and Discount as input variables (X).
4. **Select Target Variable:** Selected Sales as the target variable (y).
5. **Split the Dataset:** Divided the dataset into 80% training data and 20% testing data using `train_test_split()`.
6. **Build the Model:** Created a Linear Regression model using `LinearRegression()`.
7. **Train the Model:** Trained the model using the `fit()` method.
8. **Make Predictions:** Predicted sales values using the `predict()` method.
9. **Evaluate the Model:** Evaluated performance using Mean Absolute Error (MAE) and R² Score.

## Model Evaluation
The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average difference between actual and predicted sales values.
- **R² Score:** Measures how well the model explains the variation in sales.

## Additional Implementation
- Displayed model coefficients and intercept.
- Compared actual sales with predicted sales.
- Created a scatter plot to visualize actual and predicted sales.
- Predicted sales for a new input with Quantity = 7 and Discount = 0.10.

## Learning Outcomes
- Learned how to load and explore datasets using Pandas.
- Understood input features and target variables.
- Learned training and testing data splitting.
- Implemented Linear Regression using Scikit-learn.
- Predicted sales using a trained Machine Learning model.
- Evaluated model performance using MAE and R² Score.
- Practiced data visualization using Matplotlib.

## Conclusion
Successfully implemented a Sales Prediction model using Linear Regression. The model uses Quantity and Discount to predict sales and evaluates its performance using MAE and R² Score.

## Project Files
- `Week-1 Sales Prediction.ipynb` – Python notebook containing the implementation and outputs.
- `Sample - Superstore.csv` – Dataset used for sales prediction.
- `README.md` – Project documentation.

