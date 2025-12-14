# SecureLife Insurance - Insurance Premium Prediction

## 📌 Project Overview
SecureLife Insurance wanted a **data-driven solution** to predict customer insurance premiums. The goal was to help pricing decisions, manage risk, and improve profitability, using available customer demographics and policy details.

This project explores the data, builds predictive models, and identifies actionable insights.

---

## 🎯 Problem Statement
- **Challenge:** Premium amounts vary widely, while most features in the dataset (age, income, credit score, etc.) have weak predictive power.
- **Observation:** Premiums are heavily skewed—many low premiums, few extremely high ones—making accurate prediction difficult.
- **Goal:** Predict insurance premium amounts and determine which factors most influence them.

---

## 🧩 Dataset
- **Records:** 200,000+  
- **Features:** 20 (numerical, categorical, text)  
- **Target:** Premium Amount (highly skewed)  
- **Challenges:** Missing values, outliers, weak predictive signals

---

## 🔧 Approach

### Data Cleaning & Preprocessing
- Filled missing values.
- Applied log and square root transformations to reduce skew.
- Encoded categorical variables.
- Clipped extreme outliers to reduce noise.

### Exploratory Data Analysis (EDA)
- Checked correlations: most features weakly correlated with premiums.
- Visualized distributions and relationships with premiums.  
  *Example: Log-transformed premium distribution to reduce skewness.*

### Modeling
- Models tested: Linear Regression, Random Forest, XGBoost, LightGBM, HistGradientBoosting.
- **Best model:** HistGradientBoosting
- **Metrics:**

| Model | MAE    | MSE    | R²       |
|-------|--------|--------|----------|
| HistGradientBoosting | 0.9436 | 1.3895 | 0.0002 |
| Linear Regression    | 0.9438 | 1.3898 | -0.0001 |

---

## 🧠 Key Insights
- **Low R² explained:**  
  - Most features (age, income, credit score) have weak relationships with premiums.  
  - Premiums are skewed with extreme values.  
  - Missing critical information (claim history, policy coverage, driving behavior).  
- **Top features:** Credit score and age had small influence.  
- **Weak predictors:** Most other features do not individually predict premiums.

---

## ✅ Solution Achieved
- Built a predictive model using HistGradientBoosting.
- Improved data quality with transformations and outlier handling.
- Highlighted limitations of the dataset and areas where new data could improve prediction.

---

## 💡 Recommendations
1. **Collect More Detailed Data**
   - Claims history, coverage type, lifestyle or driving behavior.
   - Granular policy information.
2. **Advanced Modeling**
   - Explore CatBoost, ensemble stacking, or neural networks.
3. **Feature Engineering**
   - Interaction features (e.g., age × claim frequency).
   - Customer clustering or segmentation to detect hidden patterns.
4. **Business Use**
   - Segment customers based on risk.
   - Guide pricing strategies despite limited predictive power.
   - Prioritize data collection to improve future models.

---


## 📂 Tools & Libraries
- Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn)
- Machine Learning: HistGradientBoosting, XGBoost, LightGBM





