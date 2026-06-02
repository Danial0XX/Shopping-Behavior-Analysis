# Comprehensive Shopping Behavior & Sales Analysis

**Developer:** Danial Elia Samir Saad  
**Department:** Computer Science, 8th Semester  
**Institution:** Arab Academy for Science, Technology & Maritime Transport  

---

## 📌 Project Overview
This project implements an end-to-end data science pipeline to analyze customer demographics and purchasing behavior. It covers data acquisition, preprocessing, exploratory data analysis (EDA), and machine learning using Python, Pandas, Seaborn, and Scikit-Learn.

## ⚙️ Phase 1: Pipeline Responsibilities
I worked independently to design and implement the complete pipeline, taking on all engineering and analytical responsibilities:
* **Data Engineering (Phases 1 & 2):** Scraped mock HTML e-commerce data using `BeautifulSoup`, loaded CSV demographics, merged datasets on the `Customer_ID` key, and cleaned the data using Pandas (standardizing text, handling missing values via imputation, and managing outliers via IQR bounds).
* **Data Analytics (Phase 3):** Conducted EDA, binned purchase amounts into specific spending classes using `pd.qcut`, and built Seaborn visualizations.
* **Machine Learning (Phase 4):** Handled categorical feature encoding and trained a Decision Tree Classifier to predict customer spending habits.

## 📊 Phase 2: Key Findings from Visualizations
During the EDA phase, a few clear purchasing patterns emerged regarding gender and product sales:
1. **Revenue by Category and Gender:** Male customers drove the vast majority of sales in the "Electronics" category, frequently falling into the "High Spender" tier. Conversely, Female customers generated the most revenue in the "Fashion" category.
2. **Age Distribution:** The age distribution of customers was relatively consistent across all product categories. This indicates that a customer's gender and their chosen product category are much stronger predictive indicators of their overall spending class than their age alone.

## 🤖 Phase 3: Predictive Modeling Results
To predict customer spending behavior, the dataset was split into 80% training data and 20% testing data. I applied One-Hot Encoding to convert categorical variables into a machine-readable format and trained a **Decision Tree Classifier**. 

When evaluated against the test data, the model achieved an overall accuracy of **97%**. 

As detailed in the Classification Report below, the model demonstrated strong precision and recall across all spending tiers. The exceptional F1-scores confirm that the Decision Tree successfully learned the underlying purchasing patterns connecting customer demographics to their product choices.

### Classification Report

| Spending Class | Precision | Recall | F1-Score | Support |
| :--- | :--- | :--- | :--- | :--- |
| **High Spender** | 1.00 | 0.95 | 0.97 | 57 |
| **Low Spender** | 1.00 | 0.95 | 0.98 | 43 |
| **Medium Spender** | 0.92 | 1.00 | 0.96 | 60 |
| | | | | |
| **Accuracy** | | | **0.97** | **160** |
| **Macro Avg** | 0.97 | 0.97 | 0.97 | 160 |
| **Weighted Avg** | 0.97 | 0.97 | 0.97 | 160 |# Shopping-Behavior-Analysis
