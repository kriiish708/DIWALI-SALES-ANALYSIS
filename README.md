# 🎇 Diwali Sales Data Analysis (EDA)

This project performs **Exploratory Data Analysis (EDA)** on Diwali sales data to understand customer purchasing behavior based on gender, age group, marital status, occupation, state, and product category.

The goal is to derive **business insights** that can help improve marketing strategies and target the right customer segments during festive sales.

---

## 📌 Project Objectives
- Clean and preprocess raw sales data
- Analyze customer demographics
- Identify high-value customer segments
- Find top-performing states, occupations, and product categories
- Visualize insights using charts and graphs

---

## 🛠️ Tech Stack
- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## 📂 Dataset Information
- Rows: **11,239**
- Columns: **13**
- Dataset includes:
  - Customer details (Gender, Age, Marital Status, Occupation, State)
  - Product details (Product ID, Product Category)
  - Sales details (Orders, Amount)

---

## 🧹 Data Cleaning Steps
- Removed irrelevant and empty columns (`Status`, `unnamed1`)
- Handled missing values
- Converted `Amount` column to integer type
- Renamed columns for clarity
- Verified data types and consistency

---

## 📊 Exploratory Data Analysis

### 🔹 Gender Analysis
- Most buyers are **female**
- Females contribute higher total sales compared to males

### 🔹 Age Group Analysis
- Highest number of buyers belong to **26–35 years**
- Female buyers dominate this age group

### 🔹 State-wise Analysis
Top contributing states:
- Uttar Pradesh
- Maharashtra
- Karnataka

### 🔹 Marital Status Analysis
- **Married women** show higher purchasing power

### 🔹 Occupation Analysis
Major contributing professions:
- IT
- Healthcare
- Aviation

### 🔹 Product Category Analysis
Top-selling categories:
- Food
- Clothing
- Electronics

---

## 📈 Visualizations Used
- Count plots
- Bar charts
- Grouped bar plots
- Sales comparison graphs

All visualizations are created using **Matplotlib** and **Seaborn**.

---

## 🏁 Conclusion
> Married women aged **26–35 years** from **Uttar Pradesh, Maharashtra, and Karnataka**, working in **IT, Healthcare, and Aviation**, are more likely to purchase products from **Food, Clothing, and Electronics** categories during Diwali sales.

