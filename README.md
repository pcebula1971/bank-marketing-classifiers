# Comparing Classifiers

## Project summary

This project compares Logistic Regression, K-Nearest Neighbors, Decision Tree, and Support Vector Machine classifiers for a Portuguese bank's telephone marketing campaign. The business objective is to rank clients by their likelihood of subscribing to a term deposit so the bank can reduce unnecessary calls while retaining successful subscriptions.

[Open the completed Jupyter Notebook](comparing_classifiers.ipynb)

## Data

The full dataset contains 41,188 observations, 20 predictors, and the binary target `y`. The official 10% sample is used for a practical and fair comparison of all four classifiers. The final business-ready model is trained and evaluated on the full dataset.

Important preparation decisions:

- `yes`/`no` is encoded as `1`/`0`.
- Categorical values are one-hot encoded.
- Numeric values are imputed where needed and standardized.
- `unknown` is retained as an explicit categorical level.
- `pdays=999` is treated as “not previously contacted.”
- `duration` is excluded from the deployable model because it is unknown before the call.

## Evaluation

ROC AUC is the primary metric because the target is imbalanced and the business objective is ranking. Accuracy, balanced accuracy, precision, recall, F1, PR AUC, confusion matrices, and lift are also reported. Hyperparameters are selected with cross-validated grid search.

## Main findings

- A majority-class model reaches about 89% accuracy but identifies no subscribers, showing why accuracy alone is misleading.
- The seven bank-client variables provide limited discrimination.
- Using all information available before the call improves the final Logistic Regression model to approximately **0.801 ROC AUC** and **0.461 PR AUC**.
- The highest-scored 10% of clients have an observed conversion rate of about **51.5%**, capture about **45.7%** of subscriptions, and produce approximately **4.57× lift**.

## Recommendation

Rank clients by predicted probability and contact the highest-scoring segment allowed by call-center capacity. Do not use call duration for pre-call selection. Select the operating threshold from contact cost and expected deposit value, validate the approach in an A/B test, and monitor lift, conversion, calibration, subgroup performance, and drift.

## Repository structure

```text
bank-marketing-classifiers/
├── README.md
├── comparing_classifiers.ipynb
├── requirements.txt
└── data/
    └── bank-additional/
        ├── bank-additional-full.csv
        ├── bank-additional.csv
        └── bank-additional-names.txt
```

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook comparing_classifiers.ipynb
```

Then select **Kernel → Restart Kernel and Run All Cells**.

## Citation

Moro, S., Cortez, P., & Rita, P. (2014). *A Data-Driven Approach to Predict the Success of Bank Telemarketing*. Decision Support Systems. https://doi.org/10.1016/j.dss.2014.03.001
