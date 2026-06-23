# Employee Attrition Prediction

## Overview
This project was developed as part of an **AI & Machine Learning internship project**.  
The goal was to analyze employee data and build machine learning models that can predict whether an employee is likely to leave the company.

The project includes:
- Data cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Model training & evaluation
- Business recommendations based on findings

---

## Dataset Information
The dataset contains employee-related information such as:
- Age  
- Department  
- Job Role  
- Monthly Income  
- Business Travel  
- Overtime  
- Work-Life Balance  
- Years at Company  
- Job Satisfaction  
- Promotion History  

**Target Variable:**  
- Attrition (Yes/No)

---

## Project Tasks

### Task 1 – Data Loading & Exploration
- Loaded the dataset using Pandas  
- Explored rows, columns, and data types  
- Calculated attrition rate  
- Identified numeric and categorical features  

### Task 2 – Data Cleaning & Preprocessing
- Checked missing values  
- Removed irrelevant columns  
- Converted target variable into numerical format  
- Applied One-Hot Encoding  
- Scaled features using StandardScaler  

### Task 3 – Exploratory Data Analysis (EDA)
- Attrition rate by Department  
- Attrition rate by Job Role  
- Monthly Income vs Attrition  
- Work-Life Balance vs Attrition  
- Years at Company vs Attrition  

### Task 4 – Model Building
Trained and compared:
- Logistic Regression  
- Random Forest Classifier  
- Gradient Boosting Classifier  

### Task 5 – Model Evaluation
Evaluated models using:
- Accuracy  
- Precision  
- Recall  
- F1 Score  
- ROC-AUC Score  
- Confusion Matrix  

### Task 6 – Visualization
Created charts for:
- Department and Job Role Attrition  
- Monthly Income vs Attrition  
- Confusion Matrix  
- Top Feature Importances  
- ROC Curve Comparison  

### Task 7 – HR Insights & Recommendations
Generated business insights and retention recommendations based on the analysis.

---

## Results
Key findings from the analysis:
- Sales department showed the highest attrition rate.  
- Sales Representatives and Laboratory Technicians were among the highest-risk job roles.  
- Employees with lower salaries had a higher tendency to leave.  
- Overtime and frequent business travel were strong indicators of attrition.  
- Employee turnover was highest during the early years of employment.  

Among the evaluated models, **Logistic Regression** was selected as the most suitable model because it achieved the highest recall and was better at identifying employees who were likely to leave.

---

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Project Structure
```
EmployeeAttritionPrediction_Sumit/
│
├── analysis.ipynb
├── Employee_Attrition.csv
├── summary.pdf
│
├── charts/
│   ├── attrition_by_department.png
│   ├── income_vs_attrition.png
│   ├── confusion_matrix.png
│   ├── top10_feature_importance.png
│   └── roc_curve.png
│
└── README.md
```

---

## Author
**Sumit Singh**  
AI & Machine Learning Internship Project
