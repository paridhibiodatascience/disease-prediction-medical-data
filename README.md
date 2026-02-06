# Disease Prediction Using Medical Data (Diabetes)

## Overview
This project analyzes medical data to build a baseline machine learning model
that estimates diabetes risk based on patient health indicators.
The goal of the project is educational and analytical, not clinical diagnosis.

## Dataset
- Pima Indians Diabetes Dataset
- Features include Glucose, BMI, Age, Insulin, Blood Pressure, etc.
- Target variable: Outcome (0 = Non-diabetic, 1 = Diabetic)

## Methodology
1. Data loading and preprocessing
2. Handling biologically invalid zero values
3. Exploratory Data Analysis (EDA)
4. Feature selection
5. Baseline Logistic Regression model
6. Model evaluation using accuracy and confusion matrix

## Results
The analysis shows that Glucose and BMI are strongly associated with diabetes risk.
This model serves as a baseline and is not optimized for medical decision-making.

## Limitations & Ethics
- Limited dataset size and demographic scope
- Not intended for real-world medical diagnosis
- Predictions should not replace professional healthcare advice

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
