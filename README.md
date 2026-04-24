# A/B Test Analysis: Recommender System

## 📌 Project Overview

This project analyzes the A/B test `recommender_system_test`, conducted by an international e-commerce platform.

The main goal is to evaluate whether a new recommendation system improves user conversion within 14 days after registration.

---

## 🎯 Objective

- Evaluate if the new recommender system increases conversion rates  
- Validate the correctness and reliability of the A/B test  
- Identify potential issues affecting the experiment  

---

## 📊 Funnel Stages

The analysis focuses on the following funnel:

- product_page  
- product_cart  
- purchase  

---

## 🛠 Tools & Technologies

- Python (Pandas, NumPy)  
- Data Visualization (Matplotlib, Seaborn)  
- Statistical Testing (Z-test for proportions)  

---

## 🔍 Key Analysis Steps

1. Data loading and preprocessing  
2. Data cleaning (missing values, duplicates, data types)  
3. Exploratory Data Analysis (EDA)  
4. Funnel construction and conversion analysis  
5. A/B test statistical validation  
6. Identification of experiment issues  
7. Final conclusions and recommendations  

---

## ⚠️ Experiment Issues Identified

- User overlap between test groups  
- Participation in multiple tests  
- Imbalanced group sizes  
- Users outside target region  
- Active marketing campaigns  
- Strong seasonality (December effect)  
- Funnel inconsistencies (conversion > 100%)  

---

## 📈 Key Results

- Significant difference found only at **product_page** stage  
- No significant difference in **product_cart** and **purchase** stages  
- No evidence of improvement in final conversion  

---

## 💼 Business Conclusion

The new recommendation system influenced initial user behavior but did not improve final conversion rates.

Due to multiple data and experiment issues, results must be interpreted with caution.

---

## 🚀 Recommendation

- Do NOT implement the new system based on this test  
- Run a new controlled A/B test with:
  - Clean user segmentation  
  - No group overlap  
  - Balanced distribution  
  - Controlled external factors  
  - Consistent funnel tracking  

---
## 📊 Key Skills Demonstrated

- A/B testing analysis  
- Statistical hypothesis testing  
- Data cleaning and preprocessing  
- Funnel analysis  
- Business insight generation  

## ✨ Author

Verônica Vanessa  
Aspiring Data Analyst
