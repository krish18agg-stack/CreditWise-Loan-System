# 🏦 CreditWise – Loan Approval Prediction

## 📌 Project Overview

CreditWise is a Supervised Machine Learning project designed to predict whether a loan application should be **Approved or Rejected** based on an applicant's personal, financial, employment, and credit-related information.

The project aims to develop an intelligent loan approval prediction system that analyses historical applicant records and identifies patterns that influence loan approval decisions.

The goal is to build and compare multiple classification algorithms to identify a suitable predictive model.

## 🎯 Problem Statement

SecureTrust Bank, a mid-sized financial company operating across urban and rural regions of India, currently follows a manual loan verification process.

Loan officers evaluate applications based on income, employment details, credit history, and other financial information. This process can be time-consuming, inconsistent, and potentially biased.

The bank faces two major challenges:

1. Creditworthy applicants sometimes get rejected, resulting in lost business opportunities.
2. High-risk applicants sometimes get approved, potentially resulting in financial losses.

To address these challenges, this project explores a Machine Learning-based loan approval prediction system that can analyse applicant information and predict loan approval outcomes.

## 📊 Dataset Description

The dataset contains information about loan applicants and their financial backgrounds.

Each row represents an individual applicant, while each column represents a specific attribute.

### Dataset Features

**Numerical Features**
- Applicant_Income
- Coapplicant_Income
- Age
- Dependents
- Credit_Score
- Existing_Loans
- DTI_Ratio
- Savings
- Collateral_Value
- Loan_Amount
- Loan_Term

**Categorical Features**
- Employment_Status
- Marital_Status
- Loan_Purpose
- Property_Area
- Education_Level
- Gender
- Employer_Category

**Identifier**
- Applicant_ID

**Target Variable**
- Loan_Approved

| Value | Meaning |
|---|---|
| 1 | Loan Approved |
| 0 | Loan Rejected |

## 🛠️ Technologies and Libraries

The project uses the following technologies:

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **NumPy** – Numerical computations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning and model evaluation

## 🔍 Project Workflow

The project follows an end-to-end Machine Learning workflow:

1. Problem Statement and Understanding
2. Dataset Loading and Exploration
3. Exploratory Data Analysis (EDA)
4. Data Cleaning and Preprocessing
5. Feature Engineering
6. Model Building
7. Model Evaluation
8. Model Comparison
9. Final Model Selection

## 📈 Exploratory Data Analysis (EDA)

EDA is performed to understand the dataset and identify patterns, distributions, and relationships between features.

The analysis includes:

- Understanding dataset structure and data types.
- Statistical analysis of numerical features.
- Missing value and duplicate analysis.
- Univariate analysis using histograms, box plots, and count plots.
- Bivariate analysis to explore relationships between features and loan approval.
- Correlation analysis using heatmaps.

## 🤖 Machine Learning Algorithms

The following classification algorithms are planned for experimentation:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier

Models will be evaluated and compared to identify a suitable approach.

## 📏 Model Evaluation Metrics

The models will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

Special attention will be given to precision and recall because incorrect loan approval and rejection predictions can have financial consequences.

## 📁 Project Structure

```text
CreditWise-Loan-System/
│
├── data/
│   └── loan_approval_data.csv
│
├── notebooks/
│   └── CreditWise_Loan_Approval.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone (https://github.com/krish18agg-stack/CreditWise-Loan-System.git)
```

### 2. Navigate to the Project Directory

```bash
cd CreditWise-Loan-System
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` directory and execute the cells.

Make sure the dataset is available at the expected path before running the notebook.

## 🚧 Project Progress

- [x] Problem Statement
- [x] Dataset Description
- [x] Importing Required Libraries
- [x] Dataset Loading
- [x] Exploratory Data Analysis (EDA)
- [ ] Data Preprocessing
- [ ] Feature Engineering
- [ ] Model Training
- [ ] Model Evaluation
- [ ] Model Comparison
- [ ] Final Model Selection

## ⚖️ Important Considerations

Loan approval is a sensitive financial decision. Model predictions should be treated as decision-support signals rather than automatic final lending decisions.

The project will also consider potential bias in sensitive attributes and the importance of fair and responsible model evaluation.

## 🔮 Future Improvements

- Hyperparameter tuning.
- Cross-validation.
- Feature importance analysis.
- Model explainability.
- Fairness evaluation.
- Development of an interactive loan prediction interface.

## 👨‍💻 Author

**Krish Aggarwal**

Aspiring AI/ML Engineer

---

⭐ If you find this project interesting, feel free to explore the repository and its development.
