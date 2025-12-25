# 🎆 Diwali Sales Data Analysis (EDA Project)

This project performs an in-depth **Exploratory Data Analysis (EDA)** on Diwali sales data to uncover customer purchasing behavior, product performance, and revenue-driving factors using Python.

---

## 📌 Project Objective

The goal of this analysis is to:
- Understand **customer demographics**
- Identify **top-performing products, states, and zones**
- Analyze **purchase behavior across age, gender, occupation, and marital status**
- Segment customers based on **spending patterns**
- Extract **actionable business insights** from sales data

---

## 🧰 Tools & Technologies Used

- **Python**
- **Pandas** – Data cleaning & manipulation  
- **Matplotlib & Seaborn** – Data visualization  
- **Jupyter Notebook** – Analysis workflow  

---

## 📊 Dataset Overview

- **Rows:** 11,251  
- **Columns:** 15 (after cleaning: 10 useful features)
- **Key Features:**
  - Gender, Age, Age Group
  - State, Zone
  - Occupation
  - Product Category
  - Orders, Amount

---

## 🧹 Data Cleaning Steps

- Removed irrelevant columns (`User_ID`, `Cust_name`, `Product_ID`, etc.)
- Dropped null values from `Amount`
- Converted `Amount` to integer type
- Verified data types and distributions

---

## 🔍 Exploratory Data Analysis Highlights

### 👩‍🦰 Gender-Based Analysis
- Female customers contribute **significantly higher total revenue**
- Average purchase value is slightly higher for females

### 🎂 Age & Age Group Analysis
- **26–35 age group** shows the highest number of orders
- Spending peaks in **working-age adults**

### 💍 Marital Status Insights
- Unmarried customers place more orders overall
- Married customers show slightly higher average purchase value

### 🗺️ State & Zone Analysis
- **Top States by Sales:** Uttar Pradesh, Maharashtra, Karnataka, Delhi
- **Top Zone by Revenue:** Central Zone
- **Highest Average Spending Zone:** Southern Zone

### 🛍️ Product Category Performance
- **Most Purchased Categories:** Clothing & Apparel, Food, Electronics
- **Highest Average Value Categories:** Auto, Tupperware, Furniture
- High-volume categories do not always yield high revenue per order

### 👔 Occupation-Based Analysis
- **IT, Healthcare, Aviation** sectors contribute the highest revenue
- Government & Media professionals have higher average spending

---

## ⭐ Advanced Analysis

### 🧩 Customer Spending Segmentation
Customers were segmented into:
- **Low Spender**
- **Medium Spender**
- **High Spender**

**High Spenders**:
- Contribute the **largest share of total revenue**
- Primarily spend on **Food, Footwear, Furniture, and Auto products**

### 🔥 Heatmap Analysis
- Zone × Product Category heatmap revealed strong regional preferences
- Central and Southern zones dominate high-value purchases

### 📦 Conversion Funnel Analysis
- Identified product categories with:
  - High order count but low revenue
  - Low order count but high average value  
- Helps optimize pricing and marketing strategies

---

## 📈 Key Business Insights

- Female customers and working professionals are key revenue drivers
- High-value products need targeted marketing despite lower order counts
- Regional demand varies significantly by product category
- Customer segmentation is crucial for personalized marketing

---

## 🚀 Future Improvements

- Predictive modeling for customer lifetime value
- Recommendation system for product cross-selling
- Time-series analysis for seasonal demand trends

---

## 📁 Project Structure
Diwali-Sales-EDA/
│

├── Diwali_Sales.ipynb

├── Diwali_Sales_Data.csv

└── README.md


---

## 🏁 Conclusion

This EDA provides a clear understanding of Diwali sales trends and customer behavior, enabling data-driven decisions for marketing, inventory planning, and customer targeting.

