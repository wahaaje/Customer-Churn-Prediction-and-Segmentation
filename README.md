# Customer-Churn-Prediction-and-Segmentation
This project performs customer churn prediction and segmentation using a synthetic marketing dataset. It includes exploratory data analysis, data preprocessing, feature engineering, model training and evaluation, and customer segmentation to identify high-risk customer groups for targeted retention strategies.

## Project Overview

This project performs exploratory data analysis (EDA) and customer segmentation for churn prediction on a synthetic marketing dataset. The goal is to understand customer behavior patterns, identify factors contributing to churn, and segment customers into different risk groups for targeted retention strategies.

## Data

The analysis is based on a synthetic marketing dataset containing information about 1000 customers. The dataset has 7 columns:
- `customer_id`: Unique identifier for each customer.
- `signup_date`: Date when the customer signed up.
- `region`: Geographical region of the customer.
- `age`: Age of the customer.
- `purchase_frequency`: How often the customer makes purchases.
- `last_login_days`: Number of days since the customer last logged in.
- `churn_status`: Binary variable indicating whether the customer has churned (1) or not (0).

## Exploratory Data Analysis (EDA)

The EDA involved checking data types, missing values, and basic statistics. Key findings include:
- The dataset has no missing values.
- Numerical features: `age`, `purchase_frequency`, `last_login_days`, `churn_status`.
- Categorical features: `customer_id`, `signup_date`, `region`.
- The overall churn rate is approximately 26%.
- Churning customers tend to have lower `purchase_frequency` and higher `last_login_days`.
- `age` and `region` show less significant differences between churning and non-churning customers.

Distributions of features were visualized using histograms for numerical features and bar plots for categorical features. Relationships between features were explored using scatter plots and box plots.

## Data Preprocessing and Feature Engineering

The data was prepared for modeling by:
- Selecting relevant features: `purchase_frequency`, `last_login_days`, and `region`.
- Scaling numerical features using `StandardScaler`.
- One-hot encoding the categorical feature `region` using `OneHotEncoder`.
- Creating new features:
    - An interaction term between scaled `purchase_frequency` and `last_login_days`.
    - A ratio of scaled `purchase_frequency` to scaled `last_login_days` (with a small constant added to the denominator to avoid division by zero).

## Model Selection, Training, and Evaluation

A RandomForestClassifier model was chosen for churn prediction.
- The data was split into 80% training and 20% testing sets.
- The model was trained on the training data.
- The model was evaluated on the testing data using various metrics:
    - Accuracy: 0.82
    - Precision: 0.65
    - Recall: 0.54
    - F1-Score: 0.59
    - AUC: 0.80

## Customer Segmentation

Customers were segmented based on their predicted churn probabilities obtained from the trained model:
- **Low Risk:** Churn probability < 0.3
- **Medium Risk:** 0.3 <= Churn probability < 0.7
- **High Risk:** Churn probability >= 0.7

The segmentation resulted in:
- Low Risk: 721 customers
- High Risk: 190 customers
- Medium Risk: 89 customers

## Insights and Next Steps

- The analysis confirms that `purchase_frequency` and `last_login_days` are strong indicators of churn risk.
- The customer segmentation provides actionable groups for targeted retention efforts.

Potential next steps include:
- Developing specific retention campaigns for each segment, e.g., re-engagement campaigns for high-risk customers with low recent activity, loyalty programs for low-risk customers.
- Further investigation into the specific characteristics and behaviors within the High Risk and Medium Risk segments to refine retention strategies.
- Exploring other machine learning models and techniques to potentially improve churn prediction accuracy.

## Setup and Running the Project

To set up and run this project locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd <repository_name>
    ```
2.  **Install dependencies:**
    Install the required Python libraries. It's recommended to use a virtual environment.
    ```bash
    pip install pandas numpy scikit-learn seaborn matplotlib faker
    ```
3.  **Run the notebook:**
    Open and run the Jupyter Notebook `customer_churn_segmentation.ipynb` (or the name of your notebook file) to reproduce the analysis, modeling, and segmentation.

"""
