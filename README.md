# 🏡 House Price Prediction

This project predicts house prices based on multiple features such as square footage, number of bedrooms/bathrooms, location attributes, and other property characteristics.  
It applies machine learning algorithms to estimate housing prices with better accuracy using data preprocessing, feature scaling, and model evaluation.

---

## 🚀 Features

- **Data Preprocessing:** Handled missing values, performed feature scaling using `StandardScaler`.
- **Exploratory Data Analysis (EDA):** Visualized relationships between key features (e.g., sqft, condition, and price).
- **Model Implementation:** Built and compared multiple regression models:
  - Linear Regression  
  - Random Forest Regressor  
  - Decision Tree Regressor  
  - K-Nearest Neighbors (KNN)
- **Evaluation Metrics:** RMSE, MAE, and R² Score were calculated for model performance comparison.
- **Improved Accuracy:** Achieved an R² score of **0.49** after log transformation and scaling.

---

## 📊 Results Summary

| Model                | RMSE      | MAE       | R² Score |
|----------------------|-----------|-----------|-----------|
| Random Forest        | 181,952.20 | 128,771.83 | 0.49 |
| Linear Regression    | 0.78      | 0.53      | 0.45 |
| Decision Tree        | 1.05      | 0.71      | 0.00 |
| KNN                  | 0.84      | 0.57      | 0.36 |

---

## 🧠 Tech Stack

- **Language:** Python  
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `seaborn`
- **Environment:** Jupyter Notebook 

---

## ⚙️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/House_Price_Prediction.git
   cd House_Price_Prediction

2.Install dependencies:

   pip install -r requirements.txt

3.Open and run the notebook:

   jupyter notebook House_Price_Prediction.ipynb

