# XYlofy-Al-Internship-Week-Task-2

# Employee Attrition Prediction using Machine Learning

## Project Overview

This project predicts whether an employee is likely to leave the company using Machine Learning techniques. The project analyzes employee information such as salary, job role, work-life balance, and years at the company to identify factors that influence employee attrition.

The project was completed in **Google Colab** using Python.

---

## Dataset

**Dataset Name:**
WA_Fn-UseC_-HR-Employee-Attrition.csv

**Source:**
IBM HR Analytics Employee Attrition Dataset

**Number of Records:** 1470

**Target Variable:**
- Attrition
  - Yes = Employee Left
  - No = Employee Stayed

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Tasks

### Task 1 – Data Loading & Exploration
- Loaded dataset
- Displayed first 10 rows
- Checked dataset shape
- Identified target column
- Calculated attrition rate
- Counted numeric and categorical columns

### Task 2 – Data Cleaning & Preprocessing
- Checked missing values
- Removed unnecessary columns
- Converted Attrition into numeric values
- Applied One-Hot Encoding
- Scaled numerical features

### Task 3 – Exploratory Data Analysis (EDA)
- Attrition by Department
- Attrition by Job Role
- Monthly Income vs Attrition
- Work-Life Balance vs Attrition
- Years at Company vs Attrition

### Task 4 – Model Building
Built and compared three Machine Learning models:
- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

### Task 5 – Model Evaluation
Evaluated all models using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- Feature Importance

### Task 6 – Visualization
Generated the following charts:
- Attrition by Department
- Monthly Income Box Plot
- Confusion Matrix Heatmap
- Top 10 Feature Importance
- ROC Curve Comparison

### Task 7 – HR Insights
Provided business insights and recommendations based on the analysis.

---

## Folder Structure

```
EmployeeAttrition_YourName/

│── analysis.ipynb
│── README.md
│── HR_Attrition.csv
│── summary.pdf
│
└── charts/
      ├── chart1_department.png
      ├── chart2_income.png
      ├── chart3_confusion_matrix.png
      ├── chart4_feature_importance.png
      └── chart5_roc_curve.png
```

---

## Results

- Successfully cleaned and preprocessed employee data.
- Compared three Machine Learning models.
- Identified the best-performing model.
- Found the most important factors affecting employee attrition.
- Generated visualizations to support business insights.

---

## Key Findings

- Employees with lower monthly income are more likely to leave.
- Sales-related job roles show higher attrition.
- Employees in their early years at the company are at higher risk of leaving.
- Work-life balance also influences employee retention.

---

## Future Improvements

- Use larger HR datasets.
- Apply advanced models such as XGBoost.
- Deploy the model using Streamlit or Flask.
- Build a real-time employee attrition prediction dashboard.

---

## Author

**Name:** Nitinkumar Bera

**Project:** Employee Attrition Prediction using Machine Learning

**Platform:** Google Colab

**Language:** Python
