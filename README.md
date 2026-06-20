# Task 2: Telco Customer Churn Prediction

## Objective

Predict whether a customer will churn using demographic and service-related information.

## Dataset

IBM Telco Customer Churn Dataset

File

```
WA_Fn-UseC_-Telco-Customer-Churn.csv
```

Target

```
Churn
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib

---

## Workflow

### Data Loading

Read customer churn dataset.

### Data Preprocessing

- Remove CustomerID
- Handle missing values
- Convert TotalCharges to numeric
- Encode categorical variables
- Standardize numerical features

### Machine Learning Models

- Logistic Regression
- Random Forest

### Hyperparameter Tuning

GridSearchCV

### Evaluation

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Model Persistence

Save trained model using Joblib.

---

## Project Structure

Task2/
│
├── task2_telco_churn.ipynb
├── task2.py
├── telco_churn_pipeline.pkl
├── README.md
└── requirements.txt

---

## Installation

```bash
pip install pandas numpy scikit-learn joblib
```

---

## Run

```bash
python task2.py
```

or

```
task2_telco_churn.ipynb
```

---

## Output

- Trained churn prediction model
- Customer churn predictions
- Saved pipeline
- Evaluation metrics

---

## Skills Learned

- Data preprocessing
- Classification
- Feature Engineering
- Pipelines
- Hyperparameter Tuning