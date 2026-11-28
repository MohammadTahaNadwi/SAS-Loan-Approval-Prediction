# SAS Loan Approval Prediction

## Project Overview

This project was completed as part of the Data Analytical Programming module during my MSc in Data Science and Business Analytics at Asia Pacific University (APU), Malaysia.

The project focuses on analysing SME loan applications and developing a predictive model to estimate whether a loan application should be approved or rejected.

The analysis uses SAS programming and logistic regression to explore applicant information, handle missing values, build a predictive model and generate reports.

## Objectives

- Explore and analyse loan application datasets.
- Examine categorical and numerical variables.
- Identify and handle missing values.
- Perform statistical and exploratory data analysis.
- Develop a logistic regression model.
- Predict loan approval outcomes using testing data.
- Generate analytical reports and visualisations using SAS.

## Tools and Technologies

- SAS
- SAS PROC SQL
- SAS PROC CONTENTS
- SAS PROC FREQ
- SAS PROC MEANS
- SAS PROC STDIZE
- SAS PROC LOGISTIC
- SAS Macro Programming
- SAS Output Delivery System (ODS)
- Statistical Analysis
- Data Visualisation

## Dataset Description

The project uses two datasets:

- `TRAINING_DS.csv` – used for developing the logistic regression model.
- `TESTING_DS.csv` – used for generating loan approval predictions.

The datasets contain information about loan applicants, including:

| Variable | Description |
|---|---|
| SME_LOAN_ID_NO | Loan reference number |
| GENDER | Applicant's gender |
| MARITAL_STATUS | Marital status |
| FAMILY_MEMBERS | Number of family members |
| QUALIFICATION | Educational qualification |
| EMPLOYMENT | Employment status |
| CANDIDATE_INCOME | Applicant's monthly income |
| GUARANTEE_INCOME | Joint applicant's income |
| LOAN_AMOUNT | Requested loan amount |
| LOAN_DURATION | Loan repayment duration |
| LOAN_HISTORY | Previous loan repayment history |
| LOAN_LOCATION | City, town or village |
| LOAN_APPROVAL_STATUS | Loan approval outcome |

## Project Workflow

The project follows four main stages:

### 1. Sample

Imported the training and testing datasets into the SAS environment and organised them in a permanent SAS library.

### 2. Explore

Performed exploratory and statistical analysis to understand the datasets.

Techniques included:

- Metadata extraction using `PROC CONTENTS`.
- Frequency analysis using `PROC FREQ`.
- Descriptive statistics using `PROC MEANS`.
- Univariate analysis.
- Bivariate analysis.
- Examination of categorical and numerical variables.

### 3. Modify

Identified missing values and applied imputation techniques.

The project included:

- Mode imputation for categorical variables.
- Mean imputation for numerical variables.
- SQL queries to identify missing records.
- Backup copies of datasets before selected updates.
- Verification of missing values after imputation.

### 4. Model

Developed a logistic regression model using SAS `PROC LOGISTIC`.

The target variable was `LOAN_APPROVAL_STATUS`.

The model used applicant information such as income, employment, loan history, loan amount, loan duration and loan location to predict loan approval outcomes.

The trained model was then applied to the testing dataset using SAS scoring procedures.

## Results and Key Findings

The logistic regression analysis identified loan history and loan location as statistically significant variables, with p-values below the 0.05 significance level.

The report also found that several other variables, including income, gender and marital status, did not show statistically significant effects in the fitted model.

The testing dataset predictions included:

- 278 predicted approved applications.
- 60 predicted rejected applications.

The findings suggest that loan history and loan location played important roles in the model's predictions.

The analysis also highlighted potential limitations, including dependence on a small number of significant variables and possible bias or limited variation in the dataset.

No specific model accuracy percentage is reported because a verified test accuracy score was not provided in the assignment report.

## Reports and Visualisations

SAS was used to produce different reports and visualisations, including:

- Loan applicant summary reports.
- PDF reports using SAS ODS.
- Automated reports using SAS Macro Programming.
- Bar charts showing gender distribution by loan location.
- Pie charts showing predicted loan approval outcomes.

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

- Using SAS for data analysis and programming.
- Exploring and interpreting datasets.
- Handling missing data.
- Applying statistical techniques.
- Building logistic regression models.
- Using SQL and SAS Macro Programming.
- Generating reports using SAS ODS.
- Creating and interpreting data visualisations.

## Conclusion

This project demonstrated how SAS can be used to analyse financial data and develop a predictive model for loan approval.

It provided practical experience in the complete analytical process, from data exploration and preparation to model development, prediction and reporting.

The project also highlighted the importance of data quality, feature selection and model evaluation when developing predictive systems for financial decision-making.

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
Asia Pacific University, Malaysia

GitHub: [MohammadTahaNadwi](https://github.com/MohammadTahaNadwi)
