Credit Card Fraud Detection using Deep Learning

Project Overview

This project focuses on detecting fraudulent credit card transactions using Deep Learning techniques on a highly imbalanced dataset.
The objective is to identify fraudulent transactions while minimising false alarms that could impact customer experience and operational efficiency.

Business Problem

Credit card fraud represents a major challenge for financial institutions. Since fraudulent transactions account for only a tiny fraction of all transactions, traditional accuracy-based evaluation can be misleading.
The goal is to build a model capable of:
•	Detecting fraudulent transactions effectively
•	Minimising false positives
•	Maintaining a practical balance between Precision and Recall

Dataset
•	Source: Credit Card Fraud Detection Dataset

Metric	Value

Records	284,807

Features	30

Target	Class

Fraud Cases	492

•	Data Cleaning

Duplicate Records Found	1,081

Records After Cleaning	283,726

•	Class Distribution

Class	Percentage

Legitimate	99.83%

Fraud	0.17%

The dataset is highly imbalanced.

Exploratory Data Analysis

The following analyses were performed:

Missing-value analysis

Duplicate detection

Class distribution study

Transaction amount distribution

Transaction time distribution

Correlation analysis

Feature investigation

Important Fraud-Correlated Features

Feature	Correlation

V17	-0.313

V14	-0.293

V12	-0.251

V10	-0.207

V16	-0.187

Data Preprocessing

Steps Performed

Duplicate removal

Stratified train-test split

Standardisation of Time and Amount

Random seed fixing for reproducibility

Python
train_test_split(
X,
y,
test_size=0.2,
stratify=y,
random_state=42
)

Model Development

Baseline Architecture

Python

tf.keras.Sequential([
layers.Dense(32, activation='relu'),
layers.Dense(16, activation='relu'),
layers.Dense(1, activation='sigmoid')
])

Experiments Performed

Model 1

Baseline Neural Network

Model 2

He Weight Initialization

Model 3

Early Stopping

Model 4

Class Weights + Early Stopping

Model 5

Dropout Regularisation

Model 6

L2 Regularisation

Model 7

L2 + Early Stopping

Model 8

Dropout + Class Weights + Early Stopping

Model 9

Dropout + SMOTE

Model 10

Dropout + SMOTE + Early Stopping

Additional Experiments

ROC Curve Analysis

Precision-Recall Curve Analysis

Threshold Tuning

Hyperparameter Tuning

Results

Model Comparison

Model	Precision	Recall	F1 Score	AUC

Class Weights	0.105	0.878	-	0.963

Early Stopping	0.806	0.806	-	0.949

L2 Regularisation	0.732	0.837	-	0.943

L2 + Early Stopping	0.818	0.827	-	0.948

Dropout (Model 5)	0.885	0.726	0.798	0.915

Dropout + Class Weights + Early Stopping	0.050	0.884	0.095	0.972

SMOTE + Dropout	0.643	0.847	-	0.928

SMOTE + Dropout + Early Stopping	0.420	0.832	0.558	0.926

Hyperparameter Tuned Model	0.846	0.695	0.763	0.910

Final Model Selection

Selected Model

✅ Dropout Neural Network (Model 5)

Architecture:

Python

model5 = tf.keras.Sequential([
tf.keras.Input(shape=(X_train.shape[1],)),
layers.Dense(32, activation='relu'),
layers.Dense(16, activation='relu'),
layers.Dropout(0.2),
layers.Dense(1, activation='sigmoid')
])

Final Performance

Metric	Value

Precision	88.5%

Recall	72.6%

F1 Score	79.8%

AUC	91.5%

Confusion Matrix

[[56642 9]

[ 26 69]]

Interpretation

Correctly detected frauds: 69

Missed frauds: 26

False alarms: 9

Correctly classified legitimate transactions: 56,642

Key Findings

Accuracy is not reliable for highly imbalanced datasets.
Precision and Recall should be evaluated together.
Class Weighting greatly improved Recall but generated excessive false positives.
SMOTE improved fraud detection but reduced Precision.
Dropout Regularisation produced the best balanced model.
Hyperparameter tuning did not outperform the original Dropout architecture.

The Dropout Neural Network (Model 5) was selected as the final model. It achieved a Precision of 88.5%, Recall of 72.6%, F1-score of 79.8%, and AUC of 0.915. Although Class Weight and SMOTE-based models achieved higher Recall, they produced significantly more false positives. The selected model provided the best overall balance between fraud detection capability and false-alarm rate.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-Learn

TensorFlow / Keras

Imbalanced-Learn (SMOTE)
