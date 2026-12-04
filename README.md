# Machine Learning Foundations Project

## Project Overview

This project applies supervised machine learning to the UCI Bank Marketing dataset to predict whether customers will subscribe to a term deposit.

## Dataset

- Source: [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- Records: 45,211
- Original variables: 17
- Target variable: `y` (subscription: yes/no)

## Methodology

The project uses logistic regression for binary classification. Data preprocessing includes standardizing numeric variables, one-hot encoding categorical variables, and splitting the dataset into 80% training and 20% testing data.

The `duration` variable is excluded to avoid data leakage.

## Results

| Metric | Logistic Regression |
|---|---:|
| Accuracy | 89.33% |
| Precision | 66.32% |
| Recall | 17.86% |
| F1-score | 0.2815 |

The model achieved slightly higher accuracy than the majority-class baseline of 88.30%. However, its low recall indicates difficulty identifying customers who actually subscribe.

## Repository Contents

- `modeling.ipynb` — Data preprocessing, model training, evaluation, and visualizations
- `bank-full.csv` — Original dataset
- `module_summary.pdf` — Project report, interpretation, limitations, and references
- `requirements.txt` — Python dependencies
- `README.md` — Project documentation

## Running the Project

1. Open `modeling.ipynb` in Google Colab.
2. Run the notebook cells in order.
3. Review the model evaluation metrics and visualizations.

The notebook loads the dataset directly from the GitHub repository.
