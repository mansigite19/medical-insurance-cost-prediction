# medical-insurance-cost-prediction

## Overview
This project predicts medical insurance charges using machine learning regression models.

## Business Problem
A health insurance company wants to estimate medical costs based on customer information such as:
- Age
- BMI
- Smoking Status
- Number of Children
- Gender
- Region

The objective is to understand the factors affecting medical expenses and accurately predict insurance charges.

## Objective
- Identify major factors influencing insurance cost
- Compare multiple regression models
- Predict medical charges accurately
- Generate business insights

## Dataset Information
The dataset contains:
- Age
- Sex
- BMI
- Children
- Smoker
- Region
- Charges

Dataset Size: **2.7K rows and 7 columns**

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Machine Learning Models Used
- Linear Regression
- Polynomial Regression
- Ridge Regression
- Lasso Regression

## Data Preprocessing
- Missing Value Check
- Duplicate Removal
- One Hot Encoding
- Feature Scaling using StandardScaler
- Train-Test Split

## Visualizations
- Correlation Heatmap
- Feature Importance
- Residual Plot
- Actual vs Predicted Graph
- Model Comparison Chart

## Key Insights
- Smoking status is the strongest factor affecting insurance charges.
- Age and BMI significantly influence medical expenses.
- Regression models can effectively predict insurance costs.

## Project Structure
```text
medical-insurance-cost-prediction/
│── Medical_Insurance_cost_prediction_ML.ipynb
│── medical_insurance.csv
│── requirements.txt
│── README.md
```

## Future Improvements
- Model deployment using Streamlit
- More advanced regression models

## Author
Mansi Gite
