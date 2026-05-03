# Customer Churn Prediction and Retention Intelligence System

## Project Overview

This project builds a complete machine learning system to predict customer churn and provide actionable business insights. The goal is not only to identify customers who are likely to leave, but also to explain the reasons behind churn and suggest strategies to retain them.

Customer churn directly impacts business revenue and growth. By predicting churn early and understanding its drivers, companies can take proactive actions to reduce customer loss, improve retention, and increase long-term profitability.

---

## Visuals / Demo

Add screenshots or demo links here:

- EDA plots
- Model performance graphs
- Streamlit dashboard (if deployed)

---

## Key Features

- Predicts customer churn using machine learning models
- Provides probability-based risk scoring
- Identifies key factors contributing to churn
- Includes business-driven feature engineering
- Calculates potential revenue loss due to churn
- Suggests retention strategies based on customer behavior
- Structured pipeline from raw data to prediction-ready dataset

---

## Tech Stack and Requirements

### Programming Language
- Python 3.9+

### Libraries
- pandas
- numpy
- scikit-learn
- xgboost
- shap
- matplotlib
- seaborn
- streamlit

### Environment
- Virtual environment recommended (venv)

---

## Data and Preprocessing

### Dataset
- Telco Customer Churn Dataset (public dataset)

### Data Cleaning
- Removed irrelevant columns such as customerID
- Converted TotalCharges to numeric format
- Handled missing values by filling with logical defaults
- Converted target variable Churn into binary form

### Feature Engineering

Features were designed based on business understanding of churn:

- Customer lifecycle:
  - is_new_customer
  - tenure_group

- Pricing behavior:
  - avg_spend
  - is_high_charges
  - value_ratio

- Customer engagement:
  - service_count (corrected logic)
  - is_low_engagement

- Commitment:
  - contract_risk

- Payment behavior:
  - is_auto_payment

- Support and service quality:
  - has_support

- Customer stability:
  - is_family_stable

- Interaction feature:
  - high_risk_profile

These features convert raw data into meaningful behavioral signals.

---

## Model Architecture

### Problem Type
- Binary Classification

### Models Used
- Logistic Regression (baseline)
- Random Forest
- XGBoost (primary model)

### Training Strategy
- Train-test split
- Model comparison across multiple algorithms
- Focus on recall and ROC-AUC instead of only accuracy

### Key Idea
The model predicts churn probability instead of just class labels, enabling better business decision-making.

---

## Results and Evaluation

### Metrics Used
- Accuracy
- Precision
- Recall
- ROC-AUC Score

### Evaluation Focus
- High recall to identify maximum churn cases
- Balanced precision to avoid false alarms
- Model interpretability using SHAP

---

## Deployment / API

Planned or optional deployment options:

- Streamlit for interactive web app
- FastAPI for backend API
- Docker for containerization

The system can:
- Accept customer input
- Predict churn probability
- Display reasons for churn
- Show business impact in revenue terms

---

## Installation and Usage

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction

### Step 2: Create Virtual Environment

python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate  # Mac/Linux

Step 3: Install Dependencies
pip install -r requirements.txt

Step 4: Run Notebooks
jupyter notebook

Step 5: Run Main Pipeline
python main.py

Contributing and Licensing

Contributing
Fork the repository
Create a new branch
Make changes with clear commits
Submit a pull request

License

This project is open-source and available under the MIT License.

Final Note

This project focuses on building a system that connects machine learning with business understanding. Instead of only predicting churn, it explains customer behavior and supports decision-making.

The goal is to demonstrate real-world problem-solving using data, not just model building.
