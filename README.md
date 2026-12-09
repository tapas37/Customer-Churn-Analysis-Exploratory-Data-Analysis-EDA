# Telecom Customer Churn Analysis (EDA)

## Project Overview

Customer churn occurs when customers stop using a company's services. Retaining existing customers is important for businesses because losing customers can affect revenue and long-term growth.

In this project, I performed Exploratory Data Analysis (EDA) on a telecom customer dataset to understand customer behaviour and identify factors associated with customer churn.

The analysis focuses on customer demographics, account information, subscribed services, contract types, payment methods, and billing details.

## Objectives

- Understand the distribution of customer churn.
- Explore customer demographics and service usage.
- Identify patterns and relationships between customer attributes and churn.
- Clean and prepare the dataset for analysis.
- Derive insights that could support customer-retention strategies.

## Dataset

- **Dataset:** Telco Customer Churn
- **Total records:** 7,043 customers
- **Target variable:** `Churn`
- **Total columns:** 21

Some important features include:

| Feature | Description |
|---|---|
| `gender` | Customer gender |
| `SeniorCitizen` | Whether the customer is a senior citizen |
| `Partner` | Whether the customer has a partner |
| `Dependents` | Whether the customer has dependents |
| `tenure` | Number of months the customer has stayed |
| `InternetService` | Type of internet service |
| `Contract` | Customer contract type |
| `PaymentMethod` | Customer payment method |
| `MonthlyCharges` | Monthly amount charged |
| `TotalCharges` | Total amount charged |
| `Churn` | Whether the customer left the service |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Understanding
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined dataset dimensions, data types, and column information.
- Checked for missing values.

### 2. Data Cleaning and Preprocessing
- Created a copy of the original dataset for analysis.
- Converted `TotalCharges` into a numeric data type.
- Identified missing values created during numeric conversion.
- Removed 11 rows containing missing values.
- Checked and prepared columns for further analysis.

### 3. Exploratory Data Analysis

Performed different types of analysis:

- **Univariate analysis:** Examined individual customer attributes.
- **Bivariate analysis:** Explored relationships between two variables.
- **Multivariate analysis:** Investigated patterns involving multiple customer attributes.

Visualizations included:
- Count plots
- Histograms
- KDE plots
- Scatter plots
- Correlation heatmaps

### 4. Feature Engineering and Encoding
- Created tenure groups to analyze customers based on how long they stayed.
- Converted the target variable `Churn` into numerical values.
- Applied one-hot encoding to categorical variables for numerical analysis.

## Key Findings

The analysis revealed several patterns associated with customer churn:

1. **Contract Type:** Customers with month-to-month contracts showed higher churn compared with customers on longer-term contracts.

2. **Tenure:** Customers with shorter tenure were more likely to churn.

3. **Technical Support:** Customers without online security and technical support showed higher churn.

4. **Payment Method:** Electronic check users showed a higher tendency to churn.

5. **Internet Service:** Fiber optic customers showed comparatively higher churn in the dataset.

6. **Customer Demographics:** Customers with partners or dependents generally showed lower churn, while gender did not show a strong difference.

### Customer Churn Risk Patterns

The analysis highlighted the following combinations:

- **Higher-risk pattern:** Month-to-month contract, higher monthly charges, and low tenure.
- **Moderate-risk pattern:** One-year contract, medium monthly charges, and medium tenure.
- **Lower-risk pattern:** Two-year contract, lower monthly charges, and high tenure.

These are observed associations, not proof of cause and effect.

## Business Recommendations

Based on the analysis, telecom companies could consider:

- Offering incentives to customers on month-to-month contracts to encourage longer commitments.
- Providing special retention offers to newly acquired customers.
- Improving awareness and adoption of online security and technical support services.
- Reviewing pricing and service packages for customers with higher monthly charges.
- Monitoring customers using electronic check payments for potential churn risk.

## Conclusion

This project helped me understand customer churn patterns through data cleaning, feature engineering, exploratory analysis, and visualization.

The findings highlight customer contract type, tenure, service subscriptions, and payment methods as useful factors to investigate when designing customer-retention strategies.

**Note:** This project focuses on EDA and does not currently include a trained machine-learning churn prediction model.

## Author

**Tapas Parida**

GitHub: [Add your GitHub profile link]

LinkedIn: [Add your LinkedIn profile link]
