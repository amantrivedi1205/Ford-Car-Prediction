Ford Car Price Prediction

#Project Overview

This project predicts the selling price of Ford cars using Machine Learning. The notebook performs data analysis, preprocessing, feature engineering, and model training using Linear Regression.

#Objectives

Analyze factors affecting Ford car prices.

Perform Exploratory Data Analysis (EDA).

Prepare data for machine learning.

Train a Linear Regression model.

Evaluate prediction performance using R² Score.

#Technologies Used

Python

NumPy

Pandas

Matplotlib

Seaborn

Scikit-learn

Workflow

1. Data Loading

The Ford dataset (ford.csv) is loaded using Pandas.

2. Data Exploration

The notebook examines:

Dataset shape

Data types and missing values

Statistical summaries

3. Exploratory Data Analysis (EDA)

Visualizations include:

Price distribution (Histogram)

Correlation heatmap

Price vs Year boxplot

Price vs Engine Size boxplot

Price vs Transmission boxplot

Price vs Fuel Type boxplot

Mileage vs Price scatter plot

4. Data Preprocessing

Separates features and target (price).

Applies One-Hot Encoding to:

model

transmission

fuelType

Standardizes numerical features:

year

mileage

tax

mpg

engineSize

5. Model Training

Splits data into training and testing sets (80/20).

Uses Linear Regression for prediction.

6. Model Evaluation

Performance is evaluated using:

R² Score

Mean Squared Error (imported in notebook)

Input Features

Typical features used:

model

year

transmission

mileage

fuelType

tax

mpg

engineSize

Target Variable

price

Expected Output

Predicted selling price of a Ford vehicle based on its specifications.

Future Improvements

Try Random Forest Regressor

XGBoost Regressor

Hyperparameter tuning

Feature selection

Model deployment with Flask/Streamlit

Author
Aman Trivedi
