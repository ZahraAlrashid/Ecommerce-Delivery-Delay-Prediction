# Predicting Delivery Delays in E-Commerce

## Project Overview

This was a team project for the ISE 291 course. We wanted to find out if we could predict whether an online order would arrive late using information available at the time of purchase.

We chose this topic because delivery delays are a common problem that affects both customers and sellers.

## Project Objectives

- Identify orders that are likely to arrive late.
- Understand the factors related to delivery delays.
- Compare different classification models.
- Help logistics teams take early action.

## Dataset

We used the Brazilian Olist E-Commerce dataset from Kaggle.

After combining five CSV files, we had 96,470 eligible orders and 18 predictors.

Our target variable has two classes:
- 0: On time
- 1: Late

[Dataset Source](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Methodology

First, we combined and cleaned the data. We checked for duplicates, missing values, and outliers.

We also applied one-hot encoding and feature engineering to prepare the data for modeling.

We divided the data into 80% for training and 20% for testing and used 3-fold stratified cross-validation.

We compared three classification models:

- Decision Tree
- Random Forest
- AdaBoost

Since only about 7% of the orders were late, we used the F1-score to select the best model instead of relying only on accuracy.

## Key Findings

Random Forest performed best based on the validation F1-score.

The final test results were:

| Metric | Result |
|---|---:|
| Accuracy | 76.51% |
| Precision | 16.36% |
| Recall | 59.98% |
| F1-score | 0.257 |

The model correctly identified 784 late orders but also produced 4,009 false alerts.

We also found that promised delivery lead time was the most important individual predictor.

One interesting thing I learned from this project is that high accuracy does not always mean that a model is performing well, especially when the data is imbalanced.

## Limitations and Future Work

Although our model can identify many late orders, it still produces a high number of false alerts.

I think the model could be improved by using more recent data and adding more information about logistics and shipping.

The model should be used as an early warning tool rather than for automatic decisions.

## My Contribution

My part of the project mainly focused on understanding the dataset, data discovery, merging the data files, and initial data preparation.

This project helped me better understand how data analysis and machine learning can be applied to real supply chain problems.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Download the dataset from the Kaggle link above.
2. Place the five required CSV files in a folder named data.
3. Open the Jupyter Notebook.
4. Run all cells.

## Author

Zahra Alrashid

ISE 291 - Team 1

This repository is my individual GitHub submission based on our team project.
