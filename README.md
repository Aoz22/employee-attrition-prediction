# Employee Attrition Prediction

Predicting which employees are likely to leave a company, and explaining why, using machine learning.

## Business Problem

Employee attrition is costly for companies, not only financially, but also in the time and effort required for job postings, interviews, and training new employees. High attrition can disrupt operations and prevent the company from achieving its targets.

## Project Goals

1. **Predict** which employees are likely to leave the company.
2. **Explain** the main reasons behind their departure, so the HR department can take action to retain them.

## Deliverables

- A list of employees at risk of leaving, with each employee's probability of leaving.
- The main risk factors for each employee (using SHAP).
- Recommendations for the company and the HR department, based on the analysis.
- An interactive dashboard that presents the insights to stakeholders.

## Dataset

- **Source:** [HR Analytics dataset on Kaggle](https://www.kaggle.com/datasets/liujiaqi/hr-comma-sepcsv)
- **Size:** 14,999 records and 10 columns
- **Target:** `left` (1 = the employee left, 0 = the employee stayed)

## Analytic Approach

- This is a **supervised learning** problem, because the dataset contains a labeled target column (`left`).
- Specifically, it is a **binary classification** problem: we predict whether an employee will leave or stay.
- We also use **K-Means clustering** (unsupervised learning) to group the employees who left into segments with similar patterns, to support targeted recommendations.

## Success Metrics

The dataset is imbalanced (only about 24% of employees left), so **accuracy alone can be misleading**. Instead, we focus on:

- **Recall** (class 1): the model's sensitivity to employees who actually leave. This is our top priority, because missing an employee who leaves is the most expensive error.
- **Precision** (class 1): the credibility of the model's predictions, so HR does not waste effort on false alarms.
- **F1 Score:** the balance between recall and precision, used to compare models.
- **Business cost:** we choose the decision threshold that minimizes the estimated cost to the company.

## Limitations

- The data does not include external factors, such as job offers from other companies or personal circumstances.
- There are no dates, so we cannot analyze how attrition changes over time.
- Salary is only available as categories (low, medium, high), not actual values.


## Tech Stack

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn, XGBoost, SHAP, SQLite, Streamlit

## Project Structure

```
├── app/          # Streamlit dashboard
├── data/         # Dataset
├── notebooks/    # Jupyter notebooks for each phase
├── README.md
└── requirements.txt
```

## Results

Coming soon.

## How to Run

Coming soon.