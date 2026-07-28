# 🏥 Insurance Cost Prediction Using Machine Learning

## 📌 Project Overview

This project predicts **medical insurance charges** using machine learning regression algorithms. By analyzing customer information such as age, BMI, smoking status, gender, number of children, and region, the model estimates the expected insurance cost.

The project demonstrates a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and comparison.

---

## 🎯 Objectives

* Analyze the insurance dataset.
* Perform data preprocessing and exploratory data analysis.
* Train multiple regression models.
* Compare model performance using evaluation metrics.
* Predict medical insurance charges accurately.

---

## 📂 Dataset

* **Dataset:** Medical Insurance Cost Dataset
* **Records:** 1338
* **Features:** 7

### Features

| Feature  | Description                              |
| -------- | ---------------------------------------- |
| Age      | Age of the customer                      |
| Sex      | Gender                                   |
| BMI      | Body Mass Index                          |
| Children | Number of dependents                     |
| Smoker   | Smoking status                           |
| Region   | Residential region                       |
| Charges  | Medical insurance cost (Target Variable) |

---

## ⚙️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📊 Exploratory Data Analysis

The following visualizations were created:

* Age Distribution
* BMI Distribution
* Insurance Charges Distribution
* Gender Distribution
* Smoker Distribution
* Region Distribution
* Smoker vs. Insurance Charges (Box Plot)
* Correlation Heatmap

---

## 🤖 Machine Learning Models

The following regression algorithms were implemented:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

---

## 📈 Model Evaluation

The models were evaluated using:

* **MAE (Mean Absolute Error)** – Lower is better.
* **MSE (Mean Squared Error)** – Lower is better.
* **RMSE (Root Mean Squared Error)** – Lower is better.
* **R² Score** – Higher is better.

### Best Model

**Random Forest Regressor**

| Metric   |         Value |
| -------- | ------------: |
| MAE      |       2555.93 |
| MSE      | 21,420,846.46 |
| RMSE     |       4628.27 |
| R² Score |        0.8834 |

The Random Forest Regressor achieved the best overall performance, explaining approximately **88.34%** of the variation in insurance charges.

---

## 📁 Project Workflow

```text
Import Libraries
        ↓
Load Dataset
        ↓
Data Exploration
        ↓
Data Preprocessing
        ↓
Label Encoding
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Performance Comparison
        ↓
Insurance Charge Prediction
```

---

## 📌 Key Insights

* The dataset contains no missing values.
* Smoking status has a significant impact on insurance charges.
* Age also influences insurance costs.
* Random Forest Regressor outperformed the other regression models.

---

## 🚀 Future Improvements

* Hyperparameter tuning
* XGBoost and LightGBM implementation
* Web application deployment using Flask or Streamlit
* Training with larger healthcare datasets

---

## 📷 Project Output

The project includes:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Regression model implementation
* Model comparison
* Feature importance analysis
* Actual vs. Predicted visualization
* Insurance charge prediction

---

## 👨‍💻 Author

**Johan**

Computer Science Engineering Student

Machine Learning | Data Analytics | Python
