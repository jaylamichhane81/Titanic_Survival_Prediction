# 🚢 Titanic Survival Prediction (Machine Learning Project)

# Overview
This project predicts passenger survival on the Titanic using machine learning models.  
It demonstrates end-to-end data preprocessing, feature engineering, model training, and evaluation — a perfect example of applied data science using Python.

# ⚙️ Technologies Used
  Programming Language:** Python  
  Libraries:** Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn  
  Models:** Logistic Regression, K-Nearest Neighbors (KNN), Naïve Bayes, Decision Tree, Support Vector Classifier (SVC)


# Project Workflow

# Data Cleaning & Preprocessing
- Loaded the Titanic dataset using Seaborn.
- Removed unnecessary columns (`class`, `who`, `deck`, etc.).
- Handled missing values:
  - Filled missing `age` values with the mean.
  - Dropped missing `embarked` rows.

# Feature Encoding & Scaling
- Encoded categorical variables (`sex`, `embarked`) using **LabelEncoder**.
- Applied **StandardScaler** to standardize numerical features.

# Model Training
Trained and compared multiple machine learning models:
| Model | Description |
|-------|-------------|
| Logistic Regression | Baseline linear classifier |
| K-Nearest Neighbors (KNN) | Distance-based non-parametric model |
| Naïve Bayes | Probabilistic model |
| Decision Tree | Tree-based classification |
| Support Vector Classifier (SVC) | Kernel-based classifier |

# Model Evaluation
Evaluated all models using:
- **Accuracy Score**
- **Confusion Matrix**
- **Classification Report (Precision, Recall, F1-score)**

---

# Best Model
The **Support Vector Classifier (SVC)** achieved the highest accuracy and consistent performance across evaluation metrics.  
Hence, SVC was selected as the **final model**.

---

# Key Learnings
- Data preprocessing and handling missing values.  
- Encoding categorical data and scaling numerical features.  
- Comparing multiple classification models for better insights.  
- Evaluating models using classification metrics.  

---

### 📂 Repository Structure
