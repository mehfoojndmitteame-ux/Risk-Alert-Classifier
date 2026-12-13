# 🛡️ Risk Alert Classifier
### Machine Learning-Based Customer Risk Prediction System

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow)
![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 1. Project Overview

Risk Alert Classifier is a Machine Learning project designed to identify customers who may have a high financial risk.

The system analyzes customer demographic information, credit behavior, payment history, and transaction activities to classify customers into two categories:

- **Low Risk (0)**
- **High Risk (1)**

The main purpose is to help financial institutions identify potentially risky customers at an early stage.

## 🎯 2. Business Problem

Financial institutions face challenges in identifying customers who may default on payments or show risky financial behavior.

Traditional methods may fail to identify early warning signals.

This project uses Machine Learning classification algorithms to:

- Identify high-risk customers.
- Reduce missed high-risk cases.
- Analyze important risk indicators.
- Support better business decisions.

## 📊 3. Dataset Information

The project dataset contains 4,600 customer records and 19 columns, according to the project dataset documentation.

### Main Features

| Category | Features |
|---|---|
| Demographic | Age, Gender, Region, Employment Type |
| Credit Behavior | Credit Score, Missed Payments, Debt Balance |
| Transaction Activity | Monthly Transactions, Monthly Spend |
| Risk Indicators | Failed Login Attempts, Complaints |
| Target | Risk Status |

**Target Variable:**
- 0 = Low Risk
- 1 = High Risk

## ⚙️ 4. Data Preprocessing

The following preprocessing techniques are covered:

- Handling missing values.
- KNN Imputation.
- Categorical feature encoding.
- Feature scaling.
- Train-Test Split.
- Handling imbalanced data.

## 🤖 5. Machine Learning Algorithms

The project explores multiple classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### Imbalanced Data Techniques

- Under-Sampling
- Over-Sampling
- SMOTE
- ADASYN

### Hyperparameter Tuning

- RandomizedSearchCV
- GridSearchCV

## 📈 6. Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- ROC-AUC Score

Special attention is given to Recall because identifying high-risk customers is the primary business objective.

For exact evaluation scores and model comparisons, refer to the Jupyter Notebook.

## 💡 7. Business Insights

The project focuses on identifying important indicators of customer risk.

Important features investigated include:

- Average late payment days.
- Missed payments.
- Credit score.
- Credit utilization ratio.
- Cash advance activity.

These indicators can help financial institutions understand customer risk patterns.

## 🛠️ 8. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Analysis |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Imbalanced-learn | Imbalanced Data Handling |
| Jupyter Notebook | Development Environment |

## 📂 9. Project Structure

```text
Risk-Alert-Classifier/
│
├── Risk_Alert_Classifier (1).ipynb
├── README.md
├── .gitignore
│
└── dataset/
    └── Risk_Alert_Classifier_Dataset_4600.csv
```

*Note: Add the dataset folder and CSV file if you intend to distribute the dataset with the project.*

## 🚀 10. How to Run This Project

### Step 1: Clone Repository

```bash
git clone https://github.com/mehfoojndmitteame-ux/Risk-Alert-Classifier.git
```

### Step 2: Install Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Run the Notebook

Open `Risk_Alert_Classifier (1).ipynb` and execute the cells.

Make sure the dataset path is correctly configured before running the notebook.

## 🔮 11. Future Improvements

- Experiment with advanced boosting algorithms.
- Improve model performance through feature engineering.
- Optimize classification thresholds.
- Build an interactive prediction dashboard.
- Deploy the model using Streamlit or Flask.

## 👨‍💻 12. Author

**Mehfooj Ahmad**

Aspiring Data Scientist | Machine Learning Enthusiast

Skills:
- Python
- SQL
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Machine Learning

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**

