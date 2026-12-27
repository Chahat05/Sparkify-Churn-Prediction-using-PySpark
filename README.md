# Sparkify Churn Prediction with PySpark

Predicts which users of "Sparkify" (a fictional music-streaming service) are about to cancel their subscription, using PySpark MLlib on Databricks over the ~6 GB medium Sparkify event-log dataset (Udacity).

## What the notebook does

1. **Load and clean** the JSON event logs (page visits, sessions, songs played, user agent, location, subscription level).
2. **Define churn** as a user reaching the cancellation confirmation page.
3. **Exploratory analysis** of churned vs. retained users (OS, browser, location, tenure, activity over time).
4. **Feature engineering** per user: session count, average session duration, tenure in days, most frequent page/item counts, current subscription level and more, assembled into one feature vector.
5. **Modelling** with Random Forest, Gradient-Boosted Trees, Logistic Regression and Naive Bayes, then **tuning** each with `ParamGridBuilder` + 3-fold `CrossValidator` (F1 as the metric).

## Results (test set, from the notebook)

| Model | F1 | Accuracy | Precision | Recall |
|---|---|---|---|---|
| **Logistic Regression** | **0.816** | **0.833** | 0.846 | 0.957 |
| Gradient-Boosted Trees | 0.769 | 0.778 | 0.836 | 0.884 |
| Random Forest | 0.684 | 0.767 | 0.773 | 0.986 |
| Naive Bayes | 0.667 | 0.644 | 0.825 | 0.681 |

Logistic Regression was selected (notebook conclusion: F1 0.8157, accuracy 0.8388 after tuning), flagging roughly 83% of users who would churn so the business can target them with retention offers.

**Stack:** PySpark · Spark MLlib · Databricks · pandas · seaborn/matplotlib

## How to run

The code lives in Databricks archive files (`*.dbc`).

1. In Databricks: **Workspace → Import →** choose `Group 9-Sparkify-Customer-Churn-M2 (2).dbc`.
2. Attach it to a cluster (Spark 3.x) and run all cells. The notebook downloads the medium dataset from the Udacity URL inside it.

`Predict Sparkify Customer Churn Final.pptx` is the presentation of the findings. Group project.
