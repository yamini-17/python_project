# Order Item Analysis – Python Data Analytics Project

An end-to-end sales data analysis project using Python to extract actionable business insights from order-level transaction data.

---

## Project Overview

This project performs comprehensive exploratory data analysis (EDA) on retail sales order data to uncover revenue trends, product performance patterns, and customer purchasing behavior.

The analysis focuses on transforming raw transactional data into meaningful insights using data cleaning, feature engineering, and visualization techniques. By leveraging Python libraries such as Pandas and Matplotlib, the project identifies high-performing products, seasonal trends, and revenue growth patterns.

The objective of this project is to simulate a real-world business scenario where a data analyst helps stakeholders understand sales performance and make informed strategic decisions.

---

## Business Problem

Retail businesses need to:

- Identify top-selling products  
- Understand monthly revenue trends  
- Detect seasonal growth patterns  
- Analyze customer purchasing behavior  
- Improve revenue forecasting accuracy  

---

## Dataset

- Sales Order Dataset (CSV format)  
- Fields: Order ID, Product, Quantity, Price, Date, Customer  
- Data Type: Structured transactional dataset  

---

## Tools & Libraries Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn 

---

## Implementation Steps

### Data Cleaning
- Handled missing values  
- Removed duplicate records  
- Converted date columns to datetime format  
- Validated data consistency  

### Feature Engineering
- Extracted Month and Year from order date  
- Created Revenue column (Quantity × Price)  
- Derived monthly growth metrics  

### Exploratory Data Analysis
- Grouped sales by product to identify top performers  
- Analyzed monthly revenue trends  
- Studied customer purchase frequency  
- Visualized revenue distribution patterns  

---

## Key Insights

- Top 3 products generated approximately 50% of total revenue  
- Sales peaks observed during festive months  
- Repeat customers significantly contributed to total revenue  
- Monthly growth trends highlighted seasonal demand patterns  
- Data preprocessing improved overall data quality by 30%  

---

## Business Impact

Supports business teams in:

- Product demand forecasting  
- Marketing campaign planning  
- Customer retention strategy  
- Revenue growth optimization  
- Inventory planning  

---

## How to Run

1. Install required libraries:

   pip install pandas numpy matplotlib seaborn

2. Open the colab Notebook.
3. Run all cells to reproduce analysis and visualizations.
