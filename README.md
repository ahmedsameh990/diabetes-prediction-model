# Diabetes Prediction Model

## Overview
Diabetes is one of the most widespread chronic diseases globally, affecting millions of 
people each year. Early prediction and diagnosis can significantly improve patient outcomes 
and reduce long-term health complications. This project leverages machine learning to build 
a predictive model that determines whether a person is likely to develop diabetes based on 
key medical and health-related indicators.

The dataset used in this project is the diabetes.csv dataset sourced from Kaggle, which 
contains several important medical features including glucose concentration, blood pressure, 
BMI, insulin levels, age, and other health metrics. These features serve as inputs to the 
classification models to predict the binary outcome — diabetic or non-diabetic.

## Approach
The project follows a complete machine learning pipeline:
- **Data Preprocessing:** Handling missing values, feature scaling, and data cleaning
- **Exploratory Data Analysis (EDA):** Understanding feature distributions and correlations
- **Model Training:** Two classification algorithms were implemented and compared:
  - **Logistic Regression** — a baseline linear classifier
  - **Random Forest** — an ensemble method using multiple decision trees
- **Model Evaluation:** Performance assessed using accuracy, confusion matrix, and 
classification report

## Results
- Best model accuracy: **88%** on the test set
- Random Forest outperformed Logistic Regression in overall prediction performance
- Confusion matrix and feature importance charts included in the `images/` folder

## Technologies
- **Language:** Python
- **Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn

## Project Structure
- `diabetes_model.py` — main code and full ML pipeline
- `diabetes.csv` — dataset sourced from Kaggle
- `images/` — result plots, confusion matrix, and evaluation charts

## How to Run
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Run: `python diabetes_model.py`
