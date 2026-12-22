# Fraud Detection Using Machine Learning

## Project Overview
This project develops a machine learning pipeline to identify fraudulent financial transactions using a highly imbalanced credit card transaction dataset.

The main objective is to detect fraudulent transactions while evaluating the trade-off between identifying fraud and minimizing false alarms.

## Dataset
- Source: Kaggle – Credit Card Fraud Detection
- Total transactions: 284,807
- Legitimate transactions: 284,315
- Fraudulent transactions: 492
- Features: 30 (Time, V1–V28, Amount)
- Target: Class (0 = Legitimate, 1 = Fraud)

Fraudulent transactions represent approximately 0.173% of the dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Class Imbalance Analysis
Loaded the dataset and examined the distribution of legitimate and fraudulent transactions.

### 2. Exploratory Data Analysis (EDA)
- Compared transaction amounts for fraud and legitimate transactions.
- Analysed transaction patterns using elapsed hours.
- Visualized transaction distributions.

Note: The Time column represents elapsed seconds since the first transaction, not actual clock time.

### 3. Why Accuracy Is Misleading
Because fraudulent transactions represent only approximately 0.173% of the dataset, a model predicting every transaction as legitimate could still achieve approximately 99.83% accuracy.

Therefore, Precision, Recall, F1-Score, and AUC-ROC are more informative evaluation metrics.

### 4. Handling Class Imbalance
Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance the training dataset.

The training data was scaled before applying SMOTE. The test dataset was kept unchanged.

### 5. Train/Test Split
Used an 80/20 stratified train/test split to ensure fraudulent transactions were represented in both datasets.

### 6. Model Training
Trained two machine learning models:
- Logistic Regression
- Random Forest Classifier

### 7. Model Evaluation

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 5.78% | 87.10% |
| Recall | 91.84% | 82.65% |
| F1-Score | 10.88% | 84.82% |
| AUC-ROC | 97.08% | 96.85% |

### 8. Precision vs. Recall
Logistic Regression achieved higher Recall, identifying more fraudulent transactions, but generated many false alarms.

Random Forest achieved a better balance between Precision and Recall in this experiment.

### 9. Feature Importance
Random Forest feature importance analysis identified the following leading features:

1. V14
2. V10
3. V4
4. V12
5. V17
6. V3
7. V11
8. V16
9. V2
10. V9

### 10. Scalability
To process one million transactions per hour, the system could use:
- Real-time data streaming with Apache Kafka.
- Optimized model inference.
- Batch and parallel processing.
- Continuous performance monitoring.
- Regular model retraining.

## Visualizations

The `outputs` folder contains:
- `class_distribution.png`
- `transaction_amount_comparison.png`
- `fraud_by_elapsed_hour.png`
- `roc_curve.png`
- `feature_importance.png`

## Conclusion
This project demonstrates how machine learning can be used to detect fraudulent financial transactions in a highly imbalanced dataset.

Random Forest achieved the strongest overall balance between Precision, Recall, and F1-Score among the two tested models.

Further threshold tuning, model validation, and testing on new transaction data would be necessary before real-world deployment.