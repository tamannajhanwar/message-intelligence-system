# 📩 Spam Message Classification Using Machine Learning

## 📌 Project Overview

This project focuses on building a machine learning-based spam message classification system that identifies whether a message is **Spam or Legitimate**.

Three supervised machine learning algorithms are implemented and compared:
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Naive Bayes

The main objective is to understand how different classification algorithms work and evaluate their performance using various classification metrics.

## 🎯 Objectives

- Understand and prepare the dataset for machine learning.
- Perform data preprocessing and feature selection.
- Implement KNN, SVM and Naive Bayes classifiers.
- Experiment with different K values and distance metrics.
- Compare different SVM kernels (Linear, RBF and Polynomial).
- Apply Bayes' Theorem and calculate class probabilities.
- Evaluate models using classification metrics.
- Identify the best-performing classifier.

## 📂 Dataset Description

**Dataset:** Message Intelligence Dataset (5200)

The dataset contains message-related information used to classify messages as spam or legitimate.

- **Target Variable:** `spam_label`
- **Input Features:** Numerical message-related features.
- **Target Classes:**
  - 0 – Legitimate
  - 1 – Spam

The following columns were removed during preprocessing:
- `message_id`
- `timestamp`
- `message_text`

Additionally, `num_special_chars` and `messages_sent_last_24h` were excluded from the input features.

## 🛠️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## ⚙️ Project Workflow

### 1. Data Understanding and Exploration
- Loaded the dataset using Pandas.
- Examined dataset information and statistical summaries.
- Checked for duplicate records and missing values.
- Visualized feature correlations using a heatmap.

### 2. Data Preprocessing
- Removed unnecessary columns.
- Separated input features (X) and target variable (y).
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used stratified sampling to maintain class distribution.
- Applied StandardScaler for feature scaling.
- Used KNN Imputer to handle missing values.

### 3. K-Nearest Neighbors (KNN)
- Implemented KNN with K = 5.
- Applied SMOTE to handle class imbalance.
- Evaluated the model using accuracy and confusion matrix.
- Plotted the ROC-AUC curve.
- Experimented with K values from 1 to 20.
- Compared Euclidean, Manhattan and Minkowski distance metrics.
- Identified misclassified messages.

### 4. Support Vector Machine (SVM)
Implemented SVM using three different kernels:

- Linear Kernel
- RBF Kernel
- Polynomial Kernel

Also performed:
- Support vector analysis.
- Margin width analysis for the linear kernel.
- ROC-AUC evaluation.
- Comparison of SVM performance with KNN.

### 5. Naive Bayes Classifier
- Implemented Gaussian Naive Bayes.
- Applied SMOTE for class balancing.
- Evaluated classification performance.
- Calculated class probabilities for sample messages.
- Demonstrated the application of Bayes' Theorem.

### 6. Model Evaluation and Comparison

The three classifiers were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

A comparative analysis was performed to identify the best-performing model.

## 📊 Model Performance

Based on the evaluation results documented in the notebook:

| Model | Accuracy |
|---|---|
| KNN | 99.62% |
| SVM | 99.81% |
| Naive Bayes | 99.04% |

### Performance Analysis

**KNN:**
- Achieved 99.62% accuracy.
- Achieved 100% recall.
- Useful when identifying as many spam messages as possible is the priority.

**SVM:**
- Achieved the highest accuracy of 99.81%.
- Achieved 99.49% precision and 99.49% F1 score.
- Demonstrated the best overall performance.

**Naive Bayes:**
- Achieved 99.04% accuracy.
- Provides a probability-based approach to classification.
- Simple and computationally efficient.

### 🏆 Best Model

SVM was identified as the best-performing model based on overall accuracy, precision and F1 score.

KNN performed best in terms of recall, while Naive Bayes provided a simple probabilistic classification approach.

## 💡 Key Learnings

Through this project, I learned:

- Fundamentals of probability and conditional probability.
- Application of Bayes' Theorem in classification.
- Data cleaning and preprocessing techniques.
- Feature scaling and missing value imputation.
- Handling class imbalance using SMOTE.
- Working principles of KNN, SVM and Naive Bayes.
- Importance of distance metrics and SVM kernels.
- Model evaluation using classification metrics.
- Comparison of machine learning algorithms.
- Understanding precision-recall trade-offs.

## 🚀 Future Improvements

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning.
- Explore advanced feature selection techniques.
- Test models on new and unseen messages.
- Improve model generalization and reliability.
- Develop a simple web application for real-time spam detection.
