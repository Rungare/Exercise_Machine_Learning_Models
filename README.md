# 🏡 Predicting House Prices — Your First Machine Learning Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![scikit-learn](https://img.shields.io/badge/Scikit--Learn-0.24-orange)
![Kaggle](https://img.shields.io/badge/Kaggle-Intro%20to%20ML-brightgreen)

## 📌 Overview
This project is an **exercise from Kaggle's [Introduction to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) course**.  
It walks through building your **first predictive model** using the **Decision Tree Regressor** to estimate house sale prices in Iowa.

---

## 🎯 Objectives
- Understand how to **select a prediction target** (`y`) from a dataset.
- Choose relevant **predictive features** (`X`) for the model.
- Build and train a **DecisionTreeRegressor** from Scikit-learn.
- Evaluate the model’s performance using basic metrics.

---

## 🛠 Tech Stack
- **Python**
- **Pandas** for data handling
- **Scikit-learn** for machine learning
- **Jupyter Notebook** for code execution

---

## 📂 Dataset
- **Source:** [Kaggle - Housing Prices](https://www.kaggle.com/c/home-data-for-ml-course/data)
- **Key Features Used:**
  - `LotArea` — Lot size in square feet
  - `YearBuilt` — Year the house was built
  - `1stFlrSF` — First floor square feet
  - `2ndFlrSF` — Second floor square feet
  - `FullBath` — Number of full bathrooms
  - `BedroomAbvGr` — Number of bedrooms above ground
  - `TotRmsAbvGrd` — Total rooms above ground

---

## 🚀 Steps Performed
1. **Load and Review Data**
2. **Select Prediction Target (`y`)**
3. **Create Features DataFrame (`X`)**
4. **Build and Fit Decision Tree Model**
5. **Evaluate Model Performance**

---

## 📊 Sample Code
```python
from sklearn.tree import DecisionTreeRegressor

# Define model
iowa_model = DecisionTreeRegressor(random_state=1)

# Fit model
iowa_model.fit(X, y)
```

---

## 📈 Key Learnings
- Learned how to identify and define the **prediction target (`y`)**.
- Gained experience selecting relevant **predictive features (`X`)**.
- Built and trained a **DecisionTreeRegressor** model using Scikit-learn.
- Understood the importance of **feature selection** in improving model accuracy.
- Practiced evaluating a basic regression model’s performance.

---

## 👤 Author
**Evans Rung’are**  
📧 Email: evansrungare@gmail.com  
💼 [LinkedIn](https://linkedin.com/in/evans-rungare)  
🐙 [GitHub](https://github.com/Rungare)


