# 🛒 Zepto E-Commerce Inventory & Business Analysis | SQL Project

## 📌 Project Overview

This project demonstrates my practical skills in Data Analytics and Business Analytics through an end-to-end SQL analysis of Zepto's e-commerce inventory dataset.

The primary objective is to analyze product pricing, discount strategies, inventory availability, and category-level performance to generate meaningful business insights and support data-driven decision-making.

The project covers database creation, data exploration, data cleaning, business-focused SQL queries, and actionable recommendations.

## 🎯 Business Objectives

- Analyze product pricing and discount strategies across categories.
- Identify inventory availability and stock management issues.
- Evaluate potential revenue across product categories.
- Identify high-value and cost-effective products.
- Understand category-wise inventory distribution.
- Identify opportunities for pricing optimization and inventory management.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data exploration, cleaning and business analysis |
| pgAdmin | SQL query execution and database operations |
| MS Excel | CSV formatting and data preparation |
| GitHub | Project documentation and version control |

## 📁 Dataset Overview

The dataset was sourced from Kaggle and contains product inventory information originally collected from Zepto's product listings.

Each record represents a product SKU (Stock Keeping Unit), including information about pricing, discounts, product weight, category, and stock availability.

**Dataset:** [Zepto Inventory Dataset – Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset)

### Dataset Attributes

| Column | Description |
|---|---|
| sku_id | Unique product entry identifier |
| name | Product name |
| category | Product category |
| mrp | Maximum retail price |
| discountPercent | Discount percentage |
| discountedSellingPrice | Final selling price after discount |
| availableQuantity | Available inventory quantity |
| weightInGms | Product weight in grams |
| outOfStock | Product availability status |
| quantity | Quantity per package |

## 🔄 Project Workflow

### 1. Database Creation & Data Import

- Created a structured database table using appropriate SQL data types.
- Defined a primary key to uniquely identify product entries.
- Imported the CSV dataset into PostgreSQL using pgAdmin.
- Resolved data encoding issues to ensure successful data import.

### 2. Exploratory Data Analysis (EDA)

Performed initial data exploration to understand the dataset structure and identify data quality issues.

- Calculated the total number of product records.
- Identified distinct product categories.
- Checked missing and null values across columns.
- Analyzed in-stock and out-of-stock products.
- Identified repeated product names representing different SKUs.
- Examined product pricing and discount distributions.

### 3. Data Cleaning & Transformation

- Identified and removed records containing invalid zero-price values.
- Converted MRP and discounted selling prices from paise to rupees.
- Standardized pricing information for accurate analysis.
- Prepared the dataset for business-focused SQL analysis.

### 4. Business Analysis Using SQL

Developed SQL queries to address the following business questions:

1. Which are the top 10 products offering the highest discounts?
2. Which high-MRP products are currently out of stock?
3. What is the estimated potential inventory revenue for each product category?
4. Which products priced above ₹500 offer minimal discounts?
5. Which five product categories provide the highest average discounts?
6. Which products offer better value based on price per gram?
7. How can products be segmented into Low, Medium, and Bulk weight categories?
8. What is the total available inventory weight across product categories?

## 📊 Key Performance Indicators (KPIs)

- Total Product SKUs
- Total Product Categories
- In-Stock Products
- Out-of-Stock Products
- Stock Availability Rate
- Average Discount Percentage
- Potential Inventory Revenue
- Total Inventory Quantity
- Price per Gram

## 💡 Business Applications & Recommendations

The analysis supports business decision-making in the following areas:

- **Inventory Optimization:** Identify out-of-stock products and potential restocking priorities.
- **Pricing Strategy:** Evaluate product pricing and discount effectiveness.
- **Revenue Opportunities:** Identify categories with higher potential inventory revenue.
- **Product Segmentation:** Classify products based on weight, pricing, and value.
- **Promotional Strategy:** Evaluate discount distribution across product categories.
- **Inventory Planning:** Understand category-wise stock distribution to support inventory allocation.

Potential inventory revenue represents the estimated selling value of available stock, rather than actual realized sales revenue.

## 📂 Project Files

- **zepto_v2.csv** – Raw e-commerce inventory dataset.
- **zepto_SQL_data_analysis.sql** – SQL scripts for database creation, data exploration, data cleaning, and business analysis.
- **README.md** – Project documentation, methodology, and business objectives.

## 🧠 Skills Demonstrated

- SQL Querying
- Database Creation and Management
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Aggregate Functions
- Conditional Statements
- Data Segmentation
- Business KPI Analysis
- Inventory Analysis
- Pricing and Discount Analysis
- Business Problem-Solving
- Analytical Thinking

## 📈 Project Outcome

Through this project, I gained hands-on experience in analyzing real-world e-commerce inventory data using SQL. It strengthened my ability to translate business problems into analytical queries, identify meaningful patterns, evaluate pricing strategies, and generate insights that support inventory management and business decision-making.

## 👨🏻‍💻 About Me

I'm Mohammad Asjad Khan, a fresher and Data Analytics, Business Analytics, and Data Engineering enthusiast passionate about transforming data into actionable insights, solving business problems, and building efficient data solutions.


