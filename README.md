🔐 Malicious URL Detection using Machine Learning

A machine learning-based classifier designed to detect malicious URLs using feature extraction, preprocessing, and optimized ML models. This project applies scikit-learn pipelines, hyperparameter tuning, cross-validation, and visualization techniques to build a reliable and high-performing threat-detection system.

🚀 Project Highlights

🧹 URL Preprocessing & Feature Engineering
Extracted lexical and structural features using Python, enabling effective detection of suspicious patterns.

🤖 Machine Learning Classifier
Built using scikit-learn and tuned using GridSearchCV, CV evaluation, and feature selection.

🎯 93% Accuracy Achieved
Trained and evaluated on a dataset of 14,000+ benign and malicious URLs, optimizing for low false positives.

📊 Performance Visualization
Used matplotlib to display confusion matrix, ROC curve, and other evaluation metrics.

🧠 ML Workflow

Data Cleaning

Lowercasing, trimming, removing unwanted symbols

Handling duplicates or incomplete entries

Feature Extraction

URL length

Number of digits, special symbols

Presence of IP address

Suspicious keywords (e.g., "login", "verify", "free")

URL entropy

Model Training

Logistic Regression

Random Forest

SVM (optional)

Naïve Bayes

Hyperparameter Optimization

GridSearchCV

K-Fold Cross-Validation

Feature importance analysis

Evaluation

Accuracy: 93%

Confusion Matrix

Precision, Recall, F1-score

ROC-AUC Curve

🛠️ Tech Stack

Python

scikit-learn

pandas

numpy

matplotlib / seaborn

Jupyter Notebook
