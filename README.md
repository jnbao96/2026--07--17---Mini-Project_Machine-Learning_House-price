# 2026--07--17---Mini-Project_Machine-Learning_House-price
# 🏠 King County House Price Prediction

Machine Learning regression project for predicting house prices in King County using multiple regression models and feature engineering techniques.

## 👥 Team Members

- Jianing Bao
- Manu Daza
- Martin Grillo
- Bernardo Ortega

---

##  When and where?

2026 - 07 - 17

IRONHACK Bootcamp 2026 Jun - Aug

---

## 📌 Project Overview

This project aims to predict house prices based on property characteristics using supervised machine learning models.

The workflow includes:

- Data exploration
- Data preprocessing
- Feature engineering
- Model comparison
- Hyperparameter tuning
- Model evaluation

---

## 📂 Dataset

**King County House Sales Dataset**

- 21,613 observations
- 20 input features
- Target variable:
  - `price`

---

## ⚙️ Data Preprocessing

Main preprocessing steps include:

- Removing invalid observations
- Dropping unnecessary columns (`id`)
- Converting `date` to datetime
- Creating new features:
  - `sale_year`
  - `age_at_sale`
- Log transformation of house price
- One-Hot Encoding for `zipcode`
- Feature scaling experiments

---

## 🤖 Models Evaluated

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbors (KNN)
- XGBoost Regressor

Model performance was evaluated using:

- R² Score
- Train/Test comparison
- Generalization performance

---

## 📈 Results

Major findings:

- Log transformation of `price` significantly improved model performance.
- XGBoost achieved the highest prediction accuracy.
- Manual hyperparameter tuning sometimes produced better generalization than automatic search.
- Default tree-based models already provided strong performance.

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

## 📁 Repository Structure

```
├── README.md
├── notebooks
└── Slides
```

---

## 📄 License

This repository is for educational purposes only.