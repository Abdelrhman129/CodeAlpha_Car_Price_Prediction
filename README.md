# CodeAlpha_CarPricePrediction

**Task 3 — Data Science Internship @ CodeAlpha**

## 📌 Overview
This project builds a regression model that predicts the resale (selling) price of used cars
based on features such as car age, original showroom price, kilometers driven, fuel type,
seller type, and transmission.

## 📂 Dataset
`car_data.csv` — 301 used cars with the following columns: `Car_Name`, `Year`,
`Selling_Price` (target, in lakhs), `Present_Price` (original showroom price, in lakhs),
`Driven_kms`, `Fuel_Type`, `Selling_type`, `Transmission`, `Owner`.

## 🧠 What's inside
- `Car_Price_Prediction.ipynb` — full notebook: data cleaning, feature engineering
  (car age, depreciation), EDA, preprocessing (encoding + scaling), training 6 regression
  models (Linear, Ridge, Lasso, Decision Tree, Random Forest, Gradient Boosting), evaluation,
  and feature importance analysis.
- `car_data.csv` — the dataset used.
- Generated plots (`price_distribution.png`, `price_by_model.png`, `correlation_heatmap.png`,
  `scatter_relationships.png`, `model_comparison.png`, `actual_vs_predicted.png`,
  `feature_importance.png`).

## 🛠 Tools & Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## ▶️ How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Car_Price_Prediction.ipynb
```

## 📊 Key Findings
- Present_Price (original showroom price) is the strongest predictor of resale value.
- Car age is the second most important factor — older cars are worth less.
- Automatic transmission and diesel cars tend to command a small price premium.
- Ensemble models (Random Forest, Gradient Boosting) outperform simple linear regression.

## 🔗 About CodeAlpha
This project was completed as part of the CodeAlpha Data Science Internship.
Website: www.codealpha.tech
