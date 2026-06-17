## Coupon Acceptance Prediction

This project predicts whether a person will accept an in-vehicle coupon recommendation based on driving context, coupon type, weather, time, passenger information, and user behavior.

The project uses the In-Vehicle Coupon Recommendation dataset from the UCI Machine Learning Repository. The target variable is Y, where:

1 means the coupon was accepted
0 means the coupon was rejected
# Project Goal

The goal of this project is to build and compare machine learning models for binary classification. The main task is to predict coupon acceptance and identify which variables are most useful for prediction.

# Dataset

Dataset: In-Vehicle Coupon Recommendation
Source: UCI Machine Learning Repository
Task type: Binary classification

The dataset contains information about coupon recommendations shown to drivers in different scenarios. It includes variables such as:

destination
passenger
weather
temperature
time
coupon type
expiration time
user demographics
previous visit behavior

# Methodology

The project follows a standard machine learning workflow:

Data loading and inspection
Missing value analysis
Data cleaning
Exploratory data analysis
Categorical variable encoding
Train/test split
Model training
Hyperparameter tuning
Model evaluation
Feature importance interpretation

Before modelling, several variables were removed:

car, because it had many missing values
direction_opp, because it is the opposite of direction_same
toCoupon_GEQ5min, because it has only one value

Categorical variables were converted into dummy variables so they could be used in machine learning models.

# Models Used

Four models were trained and compared:

Logistic Regression
Lasso Logistic Regression
Decision Tree
Random Forest

Logistic Regression was used as an interpretable baseline model. Lasso Logistic Regression was used to reduce model complexity through L1 regularization. Decision Tree and Random Forest were used to capture non-linear patterns in the data.

# Validation

The dataset was split into:

80% training data
20% test data

Stratified sampling was used so that both sets had a similar proportion of accepted and rejected coupons.

Models were evaluated using:

Accuracy
ROC-AUC
Confusion matrix
Precision
Recall
F1-score

# Results

The Random Forest model achieved the best overall performance.

Accuracy 0.7633
ROC-AUC	0.8330

Random Forest predicted accepted coupons better than rejected coupons. It reached recall of 0. 83 for the accepted class, which means it correctly identified most accepted coupon cases.

# Key Findings

The most useful predictors were mainly contextual and behavioral variables, including:

coupon type
expiration time
destination
previous visit behavior
time and driving context

Demographic variables had weaker predictive value compared with contextual variables.

# Repository Structure

coupon-acceptance-prediction/

- README.md
- requirements.txt
- .gitignore
- notebooks/
    -> in-vehicle_coupon_acceptance.ipynb
- data/
    -> README.md

# How to Run

Clone the repository:

git clone https://github.com/LiepaGudelyte/coupon-acceptance-prediction.git
cd coupon-acceptance-prediction

Install the required packages:

pip install -r requirements.txt

Open the notebook:

jupyter notebook notebooks/in-vehicle_coupon_acceptance.ipynb
Requirements

# Main Python libraries used:

pandas
numpy
matplotlib
scikit-learn
statsmodels
jupyter
What I Learned

#This project helped me practice:

binary classification
exploratory data analysis
feature preprocessing
dummy variable encoding
logistic regression
regularization with Lasso
decision tree modelling
Random Forest modelling
ROC-AUC evaluation
confusion matrix interpretation
feature importance analysis
Limitations

The project focuses on model comparison and interpretation. Further improvements could include cross-validation for all models, additional feature engineering, more advanced ensemble methods, and testing model performance on new external data.

# Author

Liepa Gudelytė