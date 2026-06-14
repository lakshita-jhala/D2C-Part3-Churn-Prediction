\# Customer Churn Prediction



\## Project Overview



This project predicts whether a customer will churn within the next 60 days using customer behavior, transaction history, engagement metrics, and support interactions.



The objective is to identify at-risk customers early so that retention campaigns can be targeted effectively.



\## Dataset



Files used:



\* rfm\_modeling\_snapshot.csv

\* churn\_labels.csv



Target Variable:



\* churn\_next\_60d



&#x20; \* 1 = Customer churns within 60 days

&#x20; \* 0 = Customer remains active



\## Workflow



1\. Data Loading

2\. Feature Preparation

3\. Leakage Checks

4\. Train / Validation / Test Split

5\. Baseline Model (Logistic Regression)

6\. Stronger Model (Random Forest)

7\. Evaluation using multiple metrics

8\. Threshold Selection

9\. Feature Importance Analysis

10\. Model Saving



\## Model Performance



Selected Model: Logistic Regression



Metrics:



\* Accuracy: 0.8155

\* Precision: 0.8058

\* Recall: 0.7619

\* F1 Score: 0.7891

\* ROC AUC: 0.8827



Selected Threshold: 0.45



\## Key Features



Top drivers of churn:



\* recency\_days

\* monetary\_180d

\* return\_rate\_180d

\* ticket\_count\_90d

\* negative\_ticket\_rate\_90d

\* last\_visit\_days\_ago



\## Files Included



\* churn\_model.ipynb

\* model.pkl

\* metrics.json

\* README.md

\* model\_card.md

\* error\_analysis.md

\* requirements.txt



\## Loading the Model



```python

import joblib



model = joblib.load("model.pkl")

predictions = model.predict(X)

```



