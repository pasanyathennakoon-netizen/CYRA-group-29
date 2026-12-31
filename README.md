# CYRA Group 29
# Cost-Aware Network Intrusion Detection with Robustness to Unseen Attacks

## Project Description

Our project aims to develop a machine learning-based Network Intrusion Detection System (NIDS) that identifies malicious network traffic and distinguishes it from normal network activity.

The system uses supervised machine learning classification techniques to detect network attacks. It also considers the cost of missing an actual attack compared with generating a false alarm.

## Main Objectives

1. Detect benign and malicious network traffic.
2. Identify different attack types.
3. Compare multiple machine learning algorithms.
4. Reduce false negatives using cost-sensitive classification.
5. Evaluate model performance on unseen attack types.
6. Develop a Streamlit application to demonstrate the predictions.

## Dataset

**Primary dataset:** CIC-IDS2017

**Backup dataset:** UNSW-NB15

The dataset contains labelled network traffic records with approximately 80 features.

Dataset source: https://www.unb.ca/cic/datasets/ids-2017.html

## Machine Learning Algorithms

- Regularized Logistic Regression
- Naïve Bayes
- Random Forest
- Gradient Boosting
- Multilayer Perceptron (MLP)

## Evaluation Metrics

- Precision
- Recall
- Macro F1-score
- PR-AUC
- ROC-AUC
- Confusion Matrix
- Cost-weighted Score

## Team Responsibilities

- Member 1: Regularized Logistic Regression and Naïve Bayes.
- Member 2: Random Forest and Gradient Boosting.
- Member 3: Multilayer Perceptron.

## Technologies

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook and Streamlit.
