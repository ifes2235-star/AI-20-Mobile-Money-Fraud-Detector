# AI-20-Mobile-Money-Fraud-Detector
Machine learning system for detecting anomalous and potentially fraudulent mobile-money transactions.
# AI-20 — Mobile Money Fraud Detector

## 3MTT AI / Machine Learning Capstone — Group E

### Project Overview

The **Mobile Money Fraud Detector** is a machine learning system designed to identify suspicious mobile-money transactions.

Mobile-money agents and users can face fraudulent transaction patterns that may be difficult to identify manually. This project uses machine learning to analyze transaction characteristics and provide a fraud prediction together with an anomaly score.

The system combines:

- A **Random Forest Classifier** for fraud prediction
- An **Isolation Forest** for anomaly detection
- A user-facing transaction prediction function
- Model evaluation metrics
- Feature importance analysis
- Saved trained model artifacts

---

## Problem Statement

Fraudulent mobile-money transactions can result in financial losses for agents, businesses, and users.

The goal of this project is to develop a machine learning solution that can analyze transaction information and identify transactions that may be fraudulent or unusual.

The system is designed to support fraud screening by providing:

1. A fraud flag
2. Fraud probability
3. An anomaly score
4. A risk level

---

## AI-20 MVP Features

The project satisfies the four core requirements of the AI-20 brief:

### 1. Transaction Input

The model accepts transaction information including:

- Transaction step
- Transaction type
- Transaction amount
- Sender's old balance
- Sender's new balance
- Receiver's old balance
- Receiver's new balance
- Existing fraud flag indicator

### 2. Fraud Flag

The Random Forest classifier predicts whether a transaction is:

- **FRAUDULENT**
- **LEGITIMATE**

### 3. Anomaly Score

An Isolation Forest is used to identify transactions that are unusual compared with legitimate transaction patterns.

The anomaly score is presented on a **0–100 scale**:

- Lower score → less unusual
- Higher score → more unusual

### 4. Model Evaluation Metrics

The project evaluates the fraud classifier using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

---

## Machine Learning Approach

### Fraud Classification

A **Random Forest Classifier** is used as the supervised fraud detection model.

The model uses:

```text
RandomForestClassifier(
    n_estimators=100,
    class_weight="balanced",
    random_state=42
)
