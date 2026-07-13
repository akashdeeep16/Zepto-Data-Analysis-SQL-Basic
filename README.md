# 🛒 Zepto Inventory & Product Performance Analysis using SQL

## 📌 Project Overview
This project demonstrates end-to-end **SQL data analysis** on a real-world **Zepto grocery inventory dataset**. The objective is to clean the dataset, explore product inventory, and generate actionable business insights related to pricing, discounts, inventory management, and revenue estimation.
Using PostgreSQL, the project covers **data cleaning, exploratory data analysis (EDA), and business-focused SQL queries** to answer practical retail analytics questions.

# 🎯 Business Problem
Quick-commerce platforms like **Zepto** manage thousands of products across multiple categories. Understanding inventory availability, pricing strategies, discounts, and stock levels is essential for maximizing revenue and improving operational efficiency.

Business stakeholders often need answers to questions such as:
* Which products provide the highest discounts?
* Which expensive products are currently unavailable?
* Which categories generate the highest potential revenue?
* Which products offer the best value for money?
* How much inventory is available across different categories?
Answering these questions enables better pricing strategies, inventory planning, and merchandising decisions.

# 🎯 Project Objectives
* Perform data exploration and identify data quality issues.
* Clean inconsistent pricing data and remove invalid records.
* Analyze product discounts and pricing strategies.
* Estimate inventory revenue across product categories.
* Identify high-value products and stock shortages.
* Calculate price efficiency using weight-based analysis.
* Categorize products by package size.
* Generate business insights for inventory optimization.
  
# 🛠 Tech Stack

The project was built using the following technologies:

* 🐘 **PostgreSQL** – Database management and SQL querying.
* 📝 **SQL** – Data cleaning, transformation, aggregation, and business analysis.
* 📊 **Aggregate Functions** – SUM(), AVG(), COUNT().
* 🔍 **Filtering & Sorting** – WHERE, ORDER BY, DISTINCT.
* 📈 **Grouping & Aggregation** – GROUP BY, HAVING.
* ⚡ **DDL & DML** – CREATE TABLE, UPDATE, DELETE.

# 📂 Dataset

**Source:** Kaggle – Zepto Grocery Products Dataset
The dataset contains inventory information for grocery products available on Zepto.

### Dataset includes:
* SKU ID
* Product Name
* Product Category
* Maximum Retail Price (MRP)
* Discount Percentage
* Discounted Selling Price
* Available Quantity
* Product Weight
* Stock Availability
* Quantity

# 📋 Data Cleaning

Before analysis, several preprocessing steps were performed:
* Removed products with invalid pricing (MRP = 0).
* Converted price values from **Paise to Rupees**.
* Verified missing values.
* Checked duplicate product names.
* Explored product categories.
* Verified stock availability.

# 📊 Key Analysis Performed

### 📌 Inventory Overview
* Total products available
* Distinct product categories
* In-stock vs Out-of-stock products
* Duplicate product names

### 📌 Pricing & Discount Analysis
* Top products with highest discounts
* Premium products with low discounts
* Products offering the best value per gram

### 📌 Inventory Analysis
* High-value products currently out of stock
* Total inventory weight by category
* Product size classification (Low, Medium, Bulk)

### 📌 Revenue Analysis

Estimated potential revenue for every product category using:
> **Revenue = Discounted Selling Price × Available Quantity**

# 📈 Business Insights

### 💰 Discount Strategy
Products with the highest discount percentages can be used in promotional campaigns to attract price-sensitive customers.

### 📦 Inventory Management
High-priced products that are out of stock may result in lost sales opportunities and should be prioritized for replenishment.

### 📊 Revenue Planning
Revenue estimation highlights the categories contributing the highest potential sales, helping inventory managers prioritize stocking decisions.

### ⚖️ Product Value Analysis
Calculating price per gram identifies products offering the best value for customers and supports competitive pricing strategies.

### 📦 Warehouse Optimization
Grouping products into Low, Medium, and Bulk weight categories helps optimize warehouse storage and logistics planning.
# 🧠 SQL Concepts Used
* CREATE TABLE
* PRIMARY KEY
* INSERT
* DELETE
* UPDATE
* DISTINCT
* WHERE
* Data Cleaning

# 🚀 Business Value
This project demonstrates how SQL can be used to transform raw retail inventory data into actionable business insights that support:
* Pricing Optimization
* Inventory Planning
* Revenue Estimation
* Product Performance Analysis
* Stock Monitoring
* Retail Decision-Making
  
# 📷 SQL Query Screenshots
### Data Exploration

1. Count Total Records

<img width="648" height="314" alt="image" src="https://github.com/user-attachments/assets/5203d297-fa8f-4f84-b678-07b645a7a6cd" />

2. View Sample Data
<img width="940" height="287" alt="image" src="https://github.com/user-attachments/assets/1e9830cc-1d3a-4734-8b96-bb50e9e2b120" />

3. Identify Missing Values
<img width="940" height="85" alt="image" src="https://github.com/user-attachments/assets/17f3ccfd-4a88-4470-be33-bdf8730febd4" />

4. List Distinct Product Categories
<img width="522" height="936" alt="image" src="https://github.com/user-attachments/assets/749d487b-6b55-4a1b-a388-d9ebbd537c11" />

5. Products In Stock vs Out of Stock
<img width="428" height="278" alt="image" src="https://github.com/user-attachments/assets/54710e50-b6cd-42a8-8276-ccebcbd46a77" />

6. Find Duplicate Product Names
<img width="940" height="587" alt="image" src="https://github.com/user-attachments/assets/5a98413b-1a7a-430a-ac77-efebcba69c19" />

### Data Cleaning

7. Identify Products with Invalid Pricing
<img width="940" height="98" alt="image" src="https://github.com/user-attachments/assets/443e7fc7-8cd0-44e6-b2eb-8788659edfa1" />

8. Remove Invalid Price Records
<img width="738" height="369" alt="image" src="https://github.com/user-attachments/assets/789aa9a0-0ada-4748-843c-ff207be43467" />

9. Convert Prices from Paise to Rupees
<img width="598" height="938" alt="image" src="https://github.com/user-attachments/assets/e1342726-4b52-4aff-97be-0478adb1fc62" />

### Business Analysis Queries

**Q1. Find the Top 10 Best-Value Products Based on Discount Percentage**
<img width="940" height="466" alt="image" src="https://github.com/user-attachments/assets/bf0f432c-8c19-4375-9109-aa45d8c14d00" />

**Q2. Identify High-MRP Products That Are Currently Out of Stock**
<img width="940" height="303" alt="image" src="https://github.com/user-attachments/assets/1ddd945f-a1fe-4349-b3e5-244f7eb7e965" />

**Q3. Calculate Estimated Revenue for Each Product Category**
<img width="616" height="778" alt="image" src="https://github.com/user-attachments/assets/2297d1e3-54ee-4af1-9998-ac95a8c7122f" />

**Q4. Find Products with MRP Greater Than ₹500 and Discount Less Than 10%**
<img width="940" height="433" alt="image" src="https://github.com/user-attachments/assets/17e553ef-d652-49ec-ba2e-3a8e8dec3801" />

**Q5. Identify the Top 5 Categories Offering the Highest Average Discount**
<img width="611" height="381" alt="image" src="https://github.com/user-attachments/assets/1c52692f-dc1f-4d1c-a2b9-c6a8ba941c65" />

**Q6. Calculate Price per Gram for Products Weighing More Than 100 Grams**
<img width="940" height="435" alt="image" src="https://github.com/user-attachments/assets/a402f4df-9855-4ca1-b217-0c092562cd83" />

**Q7. Categorize Products into Low, Medium, and Bulk Weight Segments**
<img width="940" height="407" alt="image" src="https://github.com/user-attachments/assets/6a05efe4-3f21-4f93-b24d-222647b0ee69" />

**Q8. Calculate Total Inventory Weight for Each Product Category**
<img width="608" height="797" alt="image" src="https://github.com/user-attachments/assets/2a320faa-fed1-49a3-ba51-08f12950e6a9" />




To make it even stronger, consider creating a **Power BI dashboard** using the cleaned Zepto data. This would showcase an end-to-end workflow from **SQL → Power BI**, which is highly valued by recruiters.
