# SAS Loan Approval Prediction

## Project Overview

This project was completed as part of the Data Analytical Programming (DAP) module for my MSc in Data Science and Business Analytics at Asia Pacific University (APU), Malaysia.

The project focuses on developing a predictive model to help Lasiandra Finance Inc. (LFI) analyse SME loan applications and predict whether an application should be approved or rejected.

The analysis was conducted using SAS and followed four main stages:

1. Sample
2. Explore
3. Modify
4. Model

## Objectives

- Explore and analyse loan application data.
- Identify missing values and understand the dataset.
- Perform data cleaning and missing-value imputation.
- Examine relationships between applicant characteristics and loan approval.
- Develop a logistic regression model.
- Predict loan approval outcomes using a testing dataset.
- Generate reports and visualisations using SAS.

## Tools and Technologies

- SAS
- SAS PROC SQL
- SAS PROC FREQ
- SAS PROC MEANS
- SAS PROC STDIZE
- SAS PROC LOGISTIC
- SAS Macro Programming
- SAS Output Delivery System (ODS)
- Statistical Analysis
- Data Visualisation

## Dataset Description

The assignment uses two datasets:

- `TRAINING_DS.csv` – used to develop the predictive model.
- `TESTING_DS.csv` – used to generate loan approval predictions.

The datasets contain loan applicant information, including:

- Loan ID
- Gender
- Marital status
- Number of family members
- Qualification
- Employment status
- Applicant income
- Guarantor income
- Loan amount
- Loan duration
- Loan history
- Loan location
- Loan approval status

The original assignment instructed students not to edit the raw datasets.

**Note:** The original dataset files are not included in this repository.

## Project Workflow

### 1. Data Exploration

Used SAS procedures to examine the dataset and understand its structure.

Techniques included:
- Metadata extraction using `PROC CONTENTS`.
- Frequency analysis using `PROC FREQ`.
- Descriptive statistics using `PROC MEANS`.
- Univariate and bivariate analysis.
- Categorical and numerical variable analysis.

### 2. Data Cleaning and Missing-Value Imputation

Identified missing values in categorical and numerical variables.

The project applied:
- Mode imputation for categorical variables.
- Mean imputation for numerical variables.
- Backup datasets before selected updates.
- SQL queries to check missing values after imputation.

### 3. Logistic Regression Model

A logistic regression model was developed using `PROC LOGISTIC`.

The target variable was:

`LOAN_APPROVAL_STATUS`

The model included categorical and numerical applicant information, such as income, employment, loan history, loan amount and loan duration.

### 4. Loan Approval Prediction

The trained logistic regression model was applied to the testing dataset.

The predicted results included:
- Predicted loan approval status.
- Probability of rejection.
- Probability of approval.

The model used `Y` to represent approval and `N` to represent rejection.

### 5. Reporting and Visualisation

SAS was used to generate reports and visualisations, including:

- Loan applicant summary reports.
- PDF reports using SAS ODS.
- Automated reports using SAS Macro Programming.
- Bar charts showing gender distribution by loan location.
- Pie charts showing predicted loan approval outcomes.

## Key Findings

The report identified loan history and loan location as the only statistically significant variables in the logistic regression model, with p-values below the 0.05 threshold.

The testing predictions included:

- 278 predicted approved applications.
- 60 predicted rejected applications.

The report also highlighted limitations in the model, including its dependence on only a small number of significant variables and the possibility of bias or limited variation in the data.

The project concluded that additional and more diverse data could help improve the model.

**Important:** The report does not provide a verified classification accuracy score, so no accuracy percentage is claimed here.

## Repository Structure

```text
SAS-Loan-Approval-Prediction/
│
├── README.md
│
├── SAS_Source_Code/
│   └── loan_approval_prediction.sas
│
└── Documentation/
    ├── DAP_Assignment_Report.docx
    └── DAP_Assignment_Brief.docx
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Data exploration and statistical analysis using SAS.
- Working with categorical and numerical data.
- Handling missing values through imputation.
- Applying logistic regression to a classification problem.
- Using SAS SQL and macro programming.
- Generating reports and visualisations.
- Interpreting statistical results and identifying model limitations.

## Conclusion

This project provided practical experience in applying data analytical programming techniques to a financial prediction problem.

It demonstrated how SAS can be used to explore data, prepare datasets, develop predictive models and generate reports to support business decision-making.

The project also highlighted the importance of data quality, meaningful features and careful model evaluation.

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
Asia Pacific University (APU), Malaysia

GitHub: [MohammadTahaNadwi](https://github.com/MohammadTahaNadwi)
