# loan-prediction-project
This project applies data analysis and machine learning to predict whether a customer will accept a personal loan offer. 

# Personal Loan Acceptance Prediction

### Author
Brian Wilimzig

---

## 📘 Project Overview
This project applies data analysis and machine learning to predict whether a customer will accept a **personal loan offer**.  
The goal is to help a bank identify which customers are most likely to respond positively, improving marketing focus and campaign efficiency.

The analysis walks through the complete data science process — from data understanding and cleaning to model evaluation and business interpretation.

---

## 🧭 Workflow Summary
1. **Data Overview** – Inspected structure, variable types, and data completeness.  
2. **Data Cleaning & Preprocessing** –  
   - Removed non-informative columns like `ID`.  
   - Corrected anomalies (negative experience values).  
   - Simplified `ZIPCode` to regional groupings.  
   - Verified binary variables (0/1 only).  
3. **Feature Engineering** – Converted categorical fields to the proper data types and refined structure for modeling.  
4. **Exploratory Data Analysis (EDA)** –  
   - Univariate: visualized individual feature distributions.  
   - Multivariate: explored relationships between features and loan acceptance.  
   - Correlation analysis to identify key predictors.  
5. **Model Preparation** – Encoded categorical features, created train/test splits, and ensured balanced class proportions.  
6. **Model Building & Evaluation** –  
   - Built **Logistic Regression** and **Decision Tree** classifiers.  
   - Evaluated using Accuracy, Precision, Recall, and F1-score.  
7. **Interpretation & Recommendations** – Derived insights to guide real-world marketing decisions.

---

## 🧩 Key Findings
- **Top Predictors:** `Income`, `CCAvg`, `Mortgage`, and digital engagement variables (`Online`, `CreditCard`).  
- **Customer profile most likely to accept a loan:** higher-income, digitally active, and financially engaged individuals.  
- **Model Performance:** Both Logistic Regression and Decision Tree models performed well; Logistic Regression offered clearer interpretability, while the Decision Tree captured nonlinear patterns effectively.

---

## 💡 Business Recommendations
- Focus personal loan campaigns on **high-income, credit-active customers** using online platforms.  
- Use digital marketing channels (email, app, online banking) for highest conversion potential.  
- Provide education-based offers to mid-income customers to raise awareness.  
- Retrain models periodically to maintain accuracy as customer behaviors evolve.

---

## 🛠️ Technologies Used
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Google Colab  
- **Visualization:** Countplots, Boxplots, Correlation Heatmaps  

---

## 📂 Repository Structure
