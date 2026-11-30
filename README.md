<div align="center">

# 🍕 Pizza Sales Analysis with SQL

### 13 business questions · MySQL · Basic to advanced analysis

![MySQL](https://img.shields.io/badge/MySQL-Analysis-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Queries](https://img.shields.io/badge/SQL-13%20Questions-F08C35?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Basic%20to%20Advanced-7148C5?style=for-the-badge)

</div>

---

## 📌 Project overview

This project uses four related pizza-sales tables to answer practical questions about orders, products, quantities, and revenue. The query set moves from basic aggregations to joins, subqueries, and window functions.

## 🔎 Questions explored

| Level | Examples |
| --- | --- |
| **Basic** | Total orders and revenue, highest-priced pizza, common pizza size, top 5 ordered pizzas |
| **Intermediate** | Quantity by category, orders by hour, average daily quantity, top pizzas by revenue |
| **Advanced** | Revenue contribution, cumulative revenue, top pizzas within each category |

The complete list is in [Questions.txt](Questions.txt), and all queries are in [Pizza Sales Analysis.sql](Pizza%20Sales%20Analysis.sql).

## 🗃️ Data model

| Table | Contains |
| --- | --- |
| **orders** | Order date and time |
| **order_details** | Pizzas and quantities in each order |
| **pizzas** | Pizza size, type, and price |
| **pizza_types** | Pizza names and categories |

The analysis combines these tables using order, pizza, and pizza-type identifiers.

## 🧠 SQL concepts

**SELECT** · **JOIN** · **GROUP BY** · Aggregate functions · Subqueries · Date/time analysis · Window functions · **RANK()** · **PARTITION BY** · Cumulative totals

## 🚀 Run the analysis

1. Install or open **MySQL Workbench**.
2. Create and select the **pizza_dataset** database.
3. Run the setup statements at the start of **Pizza Sales Analysis.sql**.
4. Import the four CSV files into matching tables: **orders**, **order_details**, **pizzas**, and **pizza_types**.
5. Run the analysis queries in the SQL file.

> The SQL file creates the database and the orders/order_details tables. Create or import the pizzas and pizza_types tables from their CSV files before running queries that use them.

## 📂 Project files

| File | Purpose |
| --- | --- |
| [Pizza Sales Analysis.sql](Pizza%20Sales%20Analysis.sql) | Database setup and 13 analysis queries |
| [Questions.txt](Questions.txt) | Business questions grouped by difficulty |
| [orders.csv](orders.csv) | Order dates and times |
| [order_details.csv](order_details.csv) | Order line items and quantities |
| [pizzas.csv](pizzas.csv) | Pizza sizes and prices |
| [pizza_types.csv](pizza_types.csv) | Pizza names and categories |

## 👤 About

Created by **Aadrsh Urankar** as a practical MySQL sales-analysis project.

[GitHub profile](https://github.com/Aadrshurankar) · [LinkedIn](https://www.linkedin.com/in/aadrsh-urankar777/)

---

<div align="center">

**Pizza orders → SQL analysis → business insights** 📈

</div>
