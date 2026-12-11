# Customer Churn Analytics AI

An end-to-end Customer Churn Analytics and Prediction project using Python, Machine Learning and Streamlit. This project analyzes telecom customer behavior, identifies churn patterns, predicts customer churn probability and presents actionable retention insights through an interactive dashboard.

## Project Overview

Customer churn is a major challenge for subscription-based businesses. Understanding why customers leave helps organizations improve retention and reduce potential revenue losses.

This project explores customer churn using Exploratory Data Analysis (EDA), Logistic Regression and an interactive Streamlit dashboard.

## Objectives

- Analyze customer demographics and subscription behavior.
- Identify factors associated with customer churn.
- Perform data cleaning and feature engineering.
- Build a Logistic Regression classification model.
- Evaluate model performance using classification metrics.
- Develop an interactive dashboard for customer analysis and churn prediction.
- Generate insights to support customer retention strategies.

## Dataset

**Dataset:** IBM Telco Customer Churn

- Total records: 7,043 customers
- Original features: 21 columns
- Target variable: Churn
- Categories: Customer demographics, services, contracts and billing information.

Dataset source: [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d)

## Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model | Logistic Regression |
| Dashboard | Streamlit |
| Development | VS Code, Jupyter Notebook |
| Version Control | Git, GitHub |

## Project Structure

```text
Customer-Churn-Analytics-AI/
│
├── data/
│   ├── raw/
│   └── clean/
│
├── notebooks/
│   └── churn_project_colab.ipynb
│
├── src/
│   ├── 01_clean.py
│   ├── 02_eda.py
│   ├── 03_model.py
│   ├── features.py
│   └── utils.py
│
├── models/
│   ├── churn_model.pkl
│   ├── metrics.json
│   ├── feature_info.json
│   └── feature_importance.csv
│
├── reports/
│   └── Final_Report.md
│
├── pages/
│   ├── 1_Overview.py
│   ├── 2_Explore.py
│   ├── 3_Predictor.py
│   └── 4_Model_and_Report.py
│
├── app.py
├── _shared.py
├── requirements.txt
└── README.md
```

## Analysis & Methodology

### 1. Data Cleaning
- Handle missing values.
- Convert appropriate data types.
- Prepare data for analysis and modeling.

### 2. Exploratory Data Analysis
- Overall customer churn distribution.
- Churn across contract types.
- Customer tenure analysis.
- Monthly charges and billing patterns.
- Internet service and payment method analysis.

### 3. Feature Engineering
- Prepare numerical and categorical variables.
- Encode categorical features.
- Build a consistent preprocessing pipeline.

### 4. Machine Learning
- Logistic Regression classification.
- Training, validation and testing.
- Threshold selection using validation data.
- Evaluation on an untouched test dataset.

### 5. Interactive Dashboard

The Streamlit application includes:

- Overview: Customer KPIs and churn insights.
- Explore: Interactive customer segmentation and visualizations.
- Predictor: Individual and batch churn predictions.
- Model & Report: Model performance, methodology and evaluation.

## Model Evaluation

The original project reports the following test-set results:

| Metric | Standard Threshold (0.50) | Operating Threshold (0.36) |
|---|---:|---:|
| Accuracy | 80.13% | 77.71% |
| Precision | 66.10% | 56.49% |
| Recall | 51.60% | 69.79% |
| F1 Score | 57.96% | 62.44% |
| ROC-AUC | 84.51% | 84.51% |

The operating threshold prioritizes identifying more customers likely to churn, with an increase in false-positive predictions.

*These figures are from the original project report and should be reproduced by running the supplied pipeline.*

## Installation & Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Churn-Analytics-AI.git
cd Customer-Churn-Analytics-AI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Execute the analysis pipeline

```bash
python src/01_clean.py
python src/02_eda.py
python src/03_model.py
```

### 5. Launch the dashboard

```bash
streamlit run app.py
```

Open the local Streamlit address displayed in your terminal.

## Business Applications

- Identify customers with higher churn risk.
- Understand customer retention patterns.
- Analyze subscription and billing behavior.
- Support targeted customer retention strategies.
- Help businesses prioritize customer engagement.

## Limitations

- Uses a static public telecom dataset.
- Model predictions are not guaranteed outcomes.
- Observed relationships do not establish causation.
- Real-world deployment requires additional validation and monitoring.

Dataset: IBM Telco Customer Churn.

This repository is based on the original author's implementation. Credit is retained to acknowledge the original work.

## Author

**Kisun Ankit Kumar**
