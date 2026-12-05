# CM2604 Machine Learning Coursework: Telco Customer Churn Prediction

Predicting whether a telecom customer will churn using **K Nearest Neighbours (KNN)**,
**Logistic Regression** and **Random Forest**, compared under two experimental settings:

* **Setting A:** default hyperparameters
* **Setting B:** hyperparameters tuned with `GridSearchCV` (5 fold cross validation, F1 scoring)

**Student:** L.P.M.M. Rajarathna (RGU ID 2522796, IIT ID 20250465)

## Dataset
IBM Telco Customer Churn: 7,043 customers, 21 columns, 26.5% churn.
Source: [Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Project structure
| File or folder | Contents |
|---|---|
| `CM2604_Telco_Churn.ipynb` | Full implementation: cleaning, EDA, models, tuning, evaluation and ethics check |
| `data/` | Dataset (CSV) |
| `figures/` | Figures and results table produced by the notebook |
| `requirements.txt` | Python libraries |

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `CM2604_Telco_Churn.ipynb` in Jupyter Notebook or Google Colab (upload the `data` folder for Colab).
3. Select **Run All**.

All random processes use `random_state = 42`, so the results can be reproduced.

## Results (test set, churn class)

| Model | Setting | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|---|
| KNN | A: Default | 0.745 | 0.521 | 0.492 | 0.506 | 0.763 |
| Logistic Regression | A: Default | 0.806 | 0.658 | 0.561 | 0.606 | 0.842 |
| Random Forest | A: Default | 0.782 | 0.611 | 0.495 | 0.547 | 0.822 |
| KNN | B: Tuned | 0.777 | 0.585 | 0.551 | 0.567 | 0.826 |
| Logistic Regression | B: Tuned | 0.738 | 0.504 | 0.781 | 0.613 | 0.841 |
| **Random Forest** | **B: Tuned** | 0.769 | 0.545 | **0.775** | **0.640** | 0.839 |

The tuned Random Forest is the recommended model: it has the highest cross validation and test F1.
