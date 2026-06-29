# 🤖 Predictive Modeling (Classification) – Customer Churn Prediction

## 📖 Project Overview

This project focuses on building and evaluating machine learning classification models to predict customer churn. Using a customer churn dataset, the goal was to identify whether a customer is likely to churn based on various customer attributes and service usage patterns.

The project covers data preprocessing, model training, performance evaluation, and hyperparameter tuning to develop an effective classification model.

---

## 🎯 Objectives

* Load and inspect the customer churn dataset.
* Preprocess the data by handling categorical variables and scaling numerical features.
* Train and test multiple classification models.
* Evaluate model performance using Accuracy, Precision, Recall, and F1-Score.
* Improve model performance through hyperparameter tuning using Grid Search.

---

## 📂 Dataset Features

The dataset includes customer information such as:

| Feature                       | Description                                    |
| ----------------------------- | ---------------------------------------------- |
| State                         | Customer's state                               |
| Account Length                | Length of customer account                     |
| Area Code                     | Customer's area code                           |
| International Plan            | Whether the customer has an international plan |
| Voice Mail Plan               | Whether the customer has a voice mail plan     |
| Number of Voice Mail Messages | Total voice mail messages                      |
| Total Day Minutes             | Total daytime call minutes                     |
| Total Day Calls               | Total daytime calls                            |
| Total Day Charge              | Daytime call charges                           |
| Total Evening Minutes         | Total evening call minutes                     |
| Total Evening Calls           | Total evening calls                            |
| Total Evening Charge          | Evening call charges                           |
| Total Night Minutes           | Total night call minutes                       |
| Total Night Calls             | Total night calls                              |
| Total Night Charge            | Night call charges                             |
| Total International Minutes   | International call minutes                     |
| Total International Calls     | International call count                       |
| Total International Charge    | International call charges                     |
| Customer Service Calls        | Number of customer service calls               |
| Churn                         | Target variable (True/False)                   |

---

## 🛠️ Tools & Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

# 📊 Project Workflow

## 1. Data Loading

Loaded the customer churn dataset into a Pandas DataFrame and inspected its structure to understand the available features.

---

## 2. Data Preprocessing

Prepared the dataset for machine learning by:

* Checking for missing values.
* Handling categorical variables using encoding techniques.
* Scaling numerical features with **StandardScaler**.
* Separating the features and target variable.

---

## 3. Train-Test Split

Split the dataset into training and testing sets to evaluate the models on unseen data.

* **80%** Training Data
* **20%** Testing Data

---

## 4. Model Training

Built and trained the following classification models:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

Each model was trained using the training dataset.

---

## 5. Model Evaluation

The performance of each model was evaluated using the following classification metrics:

* Accuracy
* Precision
* Recall
* F1-Score

These metrics were used to compare the effectiveness of each model in predicting customer churn.

---

## 6. Hyperparameter Tuning

Applied **GridSearchCV** to optimize the Random Forest model by testing different combinations of parameters and selecting the best-performing model.

---

# 📈 Results

The classification models successfully predicted customer churn based on customer behavior and service usage. Model performance was compared using multiple evaluation metrics, and hyperparameter tuning further improved the selected model's predictive performance.

---

# 📚 Skills Demonstrated

* Data Preprocessing
* Feature Engineering
* Classification Modeling
* Logistic Regression
* Decision Tree Classification
* Random Forest Classification
* Feature Scaling
* Model Evaluation
* Hyperparameter Tuning with GridSearchCV
* Predictive Analytics
**Customer Churn Prediction using Python and Scikit-learn. This plassification modeling with Logistic Regression, Decision Tree, and Random Forest, model evaluation using Accuracy, Precision, Recall, and F1-Score, and hyperparameter tuning with GridSearchCV.**
# Predictive-Modeling-Classification-Customer-Churn-Prediction
