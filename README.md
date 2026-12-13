# ZeptoIQ – E-Commerce Sales & Business Intelligence Analysis

<p align="center">
  <strong>Transforming Quick-Commerce Data into Actionable Business Insights Using SQL</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-E--Commerce-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Analysis-Business%20Intelligence-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 📌 Project Overview

**ZeptoIQ** is an SQL-based E-Commerce Data Analytics project focused on analyzing product pricing, discounts, inventory availability, and category-level performance in a quick-commerce business environment.

The project uses a Zepto product dataset to explore real-world retail business scenarios, perform data cleaning, and generate meaningful insights using PostgreSQL.

The objective is to demonstrate how SQL can transform raw e-commerce data into valuable business intelligence that supports pricing strategies, inventory management, product optimization, and data-driven decision-making.

## 🎯 Project Objectives

- Analyze product pricing and discount strategies.
- Identify high-discount products and best-value offerings.
- Examine stock availability and inventory distribution.
- Evaluate category-wise estimated inventory revenue.
- Identify products with unusual pricing or inventory characteristics.
- Generate actionable insights to support retail business decisions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Database management and SQL analysis |
| SQL | Data cleaning, transformation and analysis |
| CSV | Dataset storage and data import |
| Git & GitHub | Version control and project documentation |

## 📂 Repository Structure

```text
ZeptoIQ-E-Commerce-Sales-Business-Intelligence-Analysis/
│
├── Zepto_SQL_data_analysis.sql
│   └── Database creation, data exploration,
│       data cleaning and business analysis queries
│
├── zepto_v2.csv
│   └── Raw Zepto product dataset
│
└── README.md
    └── Project documentation
```

## 📊 Dataset Description

The project uses a CSV dataset containing approximately 3,700 product records from a quick-commerce retail environment.

The dataset includes the following attributes:

| Column | Description |
|---|---|
| sku_id | Unique product identifier |
| category | Product category |
| name | Product name |
| mrp | Maximum Retail Price |
| discountPercent | Discount percentage |
| availableQuantity | Available inventory quantity |
| discountedSellingPrice | Selling price after discount |
| weightInGms | Product weight in grams |
| outOfStock | Product stock availability status |
| quantity | Product quantity information |

## 🔍 Project Workflow

### 1. Database Creation

- Created the `zepto` table using PostgreSQL.
- Defined appropriate data types for product attributes.
- Established `sku_id` as the primary key.

### 2. Data Exploration

- Examined the total number of records.
- Retrieved sample product records.
- Identified missing and NULL values.
- Explored unique product categories.
- Compared in-stock and out-of-stock products.
- Identified products appearing under multiple SKUs.

### 3. Data Cleaning

- Identified products with zero MRP or selling prices.
- Removed records with invalid MRP values.
- Converted price values from paise into Indian Rupees.
- Checked data consistency across product attributes.

### 4. Business Analysis

Performed SQL queries to answer eight business questions:

| No. | Business Question | SQL Concepts |
|---|---|---|
| 01 | What are the top 10 best-value products based on discount percentage? | ORDER BY, LIMIT |
| 02 | Which high-MRP products are currently out of stock? | WHERE, AND |
| 03 | What is the estimated inventory revenue for each category? | SUM(), GROUP BY |
| 04 | Which products have an MRP above ₹500 and discounts below 10%? | Filtering, AND |
| 05 | Which five categories offer the highest average discount? | AVG(), ROUND(), GROUP BY |
| 06 | What is the price per gram of products weighing at least 100 grams? | Calculations, ROUND() |
| 07 | How can products be classified into Low, Medium and Bulk weight categories? | CASE WHEN |
| 08 | What is the total inventory weight across product categories? | SUM(), GROUP BY |

## 💡 Key Business Insights

The SQL analysis is designed to help identify:

- **Pricing Opportunities:** Products offering higher discounts and better customer value.
- **Inventory Management:** High-priced products that are unavailable for purchase.
- **Category Performance:** Categories with higher estimated inventory value.
- **Discount Optimization:** Product categories with comparatively higher average discounts.
- **Product Value:** Cost efficiency based on selling price per gram.
- **Inventory Distribution:** Weight-based product segmentation and category-level inventory weight.

These analyses provide a foundation for evaluating pricing, inventory allocation, and product assortment decisions.

## ⚙️ How to Run the Project

### Prerequisites

- PostgreSQL installed on your system.
- pgAdmin or any PostgreSQL-compatible SQL client.
- Git installed (optional, for cloning the repository).

### Step 1: Clone the Repository

```bash
git clone https://github.com/cherry2695/ZeptoIQ-E-Commerce-Sales-Business-Intelligence-Analysis.git
```

### Step 2: Navigate to the Project

```bash
cd ZeptoIQ-E-Commerce-Sales-Business-Intelligence-Analysis
```

### Step 3: Create a Database

Create a PostgreSQL database named:

```sql
CREATE DATABASE zepto_db;
```

Connect to the `zepto_db` database using pgAdmin or your preferred SQL client.

### Step 4: Import the Dataset

1. Open pgAdmin.
2. Connect to the `zepto_db` database.
3. Use the Import/Export Data option to import `zepto_v2.csv` into the `zepto` table.
4. Ensure the CSV header is enabled and the column mapping matches the SQL table structure.

**Note:** The SQL script contains the table creation statement. If you create the table using the script first, import the CSV data into that existing table and map the CSV fields to the corresponding columns. Let PostgreSQL generate `sku_id` if the CSV does not contain it.

### Step 5: Execute SQL Queries

Open `Zepto_SQL_data_analysis.sql` in pgAdmin or another PostgreSQL SQL editor.

Execute the queries section by section to perform:

- Database exploration
- Data quality checks
- Data cleaning
- Business analysis

## 📈 Skills Demonstrated

- PostgreSQL Database Management
- SQL Query Writing
- Data Exploration and Cleaning
- Data Aggregation and Transformation
- GROUP BY and HAVING
- Aggregate Functions
- Subqueries and Conditional Logic
- CASE WHEN Statements
- Business Intelligence
- Retail and E-Commerce Analytics
- Analytical Problem-Solving

## 🚀 Future Enhancements

- Develop an interactive Power BI dashboard.
- Perform advanced sales and inventory trend analysis using transactional data.
- Add customer purchase behavior analysis.
- Analyze product category performance through visualizations.
- Automate recurring SQL reports.

## 👨‍💻 Author

**Chanikya**

- GitHub: [@cherry2695](https://github.com/cherry2695)
- LinkedIn: [Connect with me](https://linkedin.com/in/amancha-chanikya/)

---
<p align="center">
  <strong>ZeptoIQ – Turning E-Commerce Data into Business Intelligence.</strong>
</p>
