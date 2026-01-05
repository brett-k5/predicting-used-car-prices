# Building a Machine Learning Model to Project Used Car Prices For Used Car Dealership Rusty Bargain

## 📌 Project Overview
This project trains and evaluates multiple regression models to predict **car prices** based on vehicle features such as mileage, fuel type, engine specifications, and other attributes.

The data for this project can be downloaded here: https://practicum-content.s3.us-west-1.amazonaws.com/datasets/car_data.csv

The following machine learning models are implemented and compared:

### 1. Random Forest Regressor
An ensemble learning method that builds multiple decision trees and averages their predictions to improve accuracy and reduce overfitting.

### 2. CatBoost Regressor
A gradient boosting model that handles categorical features efficiently and requires minimal preprocessing.

### 3. LightGBM Regressor
A fast and efficient gradient boosting framework optimized for large datasets and high performance.

### 4. Linear Regression
A simple and interpretable baseline model that assumes a linear relationship between input features and the target variable.

### 5. XGBoost Regressor
A powerful gradient boosting model that builds trees sequentially to minimize prediction error and is widely used for high-performance tabular data modeling.


The goal is to assess model performance and identify the most effective approach for car price prediction.

LightGBM Regressor ended up performing the best with an rmse score of 2,744.10 (on a target variable with a Standard Deviation of 4,818.47)

---

## Data Pre Processing Problems
Before we train the models we need to prepare the data. This data presented the following obstacles:
1. Superfluous features
2. Rare classes in the model feature
3. Outlier feature values
4. Too many NaN values to drop.
5. Since it is a regressio task, certain features had to be encoded for certain models.

## Data Pre Processing Solutions
1. Superfluous features were easy. We just dropped those.
2. We grouped rare classes in the model feature by grouping them into the categories: Luxury, Midrange, Economy. Since these groupings are relevant to the target variable which is car price. 
3. We exposed the outliers and their distance from the rest of the data with box plots. Moreoer, we looked up edge cases for the target variable car price as well as horse power. These allowed us to identify values that were obviously mistakes. All obvious mistakes and outliers were simply dropped from the data
4. Since there were too many NaN values to simply drop those rows, I trained a KNN algorithm to impute them. We tested the KNN algorithm's accuracy on samples we had all of the data for and found it made predictions with over 80 percent accuracy Ffr the 'not_repaired', 'fuel_type', and 'gearbox' variables but not the 'model' variable. Therefore we imputed NaN values for 'not_repaired', 'fuel_type' and 'gearbox'. 
5. Since certain models,like CatBoost, can handle categorical variables natively (even for regression problems) we simply created to versions of the dataset: one with encodings for categorical variables and one without them.

After finishing cleaning the data and checking for any collinearity, we were ready to train our models. 

## 🧠 Model Scores:
Linear Regression: RMSE 4,052.22

Random Forest Regressor: RMSE 4,954.85

XGBoost Regressor: RMSE 4,954.86

CatBoost Regressor: RMSE 3,035.34

LightGBM Regressor: RMSE 2,749.72

It should be noted that all of the training was done with CPU so the hyperparameter tuning for some of the gradient boosting methods was constrained by time and the results may have turned out differently if they had been trained on GPU. 

## Replicating this project
This  project can be easily replicated by simply downloading the jupyter notebook, dowloading the dataset, installing with pip install -r requirementstxt, and running the code. The script is contained in one jupyter notebook so it is very straightforward to run.

