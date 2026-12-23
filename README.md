# SQL Joins & Relational Database Analysis

## Overview

This project explores relational database analysis using SQL, SQLite, and Python. It focuses on querying and combining data across multiple related tables within a Customer Relationship Management (CRM) database based on the Northwind dataset.

The lab simulates a business analytics scenario in which a sales team needs insights into employee performance, customer relationships, office distribution, payments, and product sales.

Through practical SQL exercises, the project demonstrates how relational databases can be used to extract meaningful insights from interconnected datasets.

## Technologies Used

- **SQL** – Data querying, joins, subqueries, and aggregation.
- **SQLite** – Relational database management.
- **Python** – Executing and managing SQL queries.
- **Pandas** – Extracting query results into structured DataFrames.
- **Jupyter Notebook** – Interactive development and analysis.

## Database Structure

The project uses a CRM database containing eight interconnected tables:

| Table | Description |
|---|---|
| `customers` | Customer contact information and credit limits. |
| `employees` | Employee details and sales representatives. |
| `offices` | Office locations and geographical information. |
| `orders` | Customer order records. |
| `orderdetails` | Individual products and quantities within orders. |
| `products` | Product information and pricing. |
| `productlines` | Product categories and descriptions. |
| `payments` | Customer payment records. |

The Entity Relationship Diagram (ERD) illustrates how these tables connect through shared keys and relationships.

## SQL Concepts Covered

### 1. SQL Joins

Working with multiple related tables to retrieve connected information.

- `INNER JOIN`
- `LEFT JOIN`
- Combining results with `UNION`
- Joining multiple tables.
- Identifying unmatched records.
- Understanding relationships through primary and foreign keys.

### 2. Filtering and Data Retrieval

Applying conditions to retrieve relevant business information.

- Using `WHERE` conditions.
- Filtering NULL values.
- Identifying customers without orders.
- Retrieving employees based on office locations.

### 3. Aggregate Functions

Summarizing business data using SQL functions.

- `COUNT()` – Counting customers, employees, and orders.
- `SUM()` – Calculating total product quantities sold.
- `AVG()` – Calculating average customer credit limits.

### 4. Grouping and Sorting

Organizing records to identify business trends.

- `GROUP BY` for categorical analysis.
- `HAVING` for filtering aggregated results.
- `ORDER BY` for sorting query results.
- `DISTINCT` for identifying unique records.

### 5. Subqueries and Common Table Expressions

Breaking down complex analytical problems into smaller queries.

- Nested SQL queries.
- Subqueries with `IN`.
- Common Table Expressions (CTEs).
- Using intermediate query results to identify underperforming products and associated sales representatives.

### 6. Data Type Handling

Using `CAST()` to convert payment amounts into numerical values for accurate sorting and analysis.

## Business Questions Explored

The exercises address practical business questions, including:

- Which employees work in the Boston office?
- Are there offices without assigned employees?
- Which employees have no associated office information?
- Which customers have never placed an order?
- What are the highest customer payment amounts?
- Which sales representatives manage customers with high average credit limits?
- Which products generate the highest sales volumes?
- How many unique customers purchase each product?
- How are customers distributed across different offices?
- Which employees have sold products with relatively low customer reach?

## Project Structure

```text
SQL-RELATIONS-LAB/
│
├── ERD.png
├── SQLJoinsSubQueriesLab.ipynb
├── data.sqlite
└── main.py
```

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Pandas
- SQLite3

### Installation

1. Clone the repository:

```bash
git clone https://github.com/sirgunga/SQL-RELATIONS-LAB.git
```

2. Navigate to the project directory:

```bash
cd SQL-RELATIONS-LAB
```

3. Install Pandas:

```bash
pip install pandas
```

### Running the Project

Launch the Jupyter Notebook:

```bash
jupyter notebook
```

Open `SQLJoinsSubQueriesLab.ipynb` and execute the exercises.

The notebook connects directly to `data.sqlite` using Python's built-in `sqlite3` library.

## Learning Outcomes

Through this project, I developed practical experience in:

- Querying relational databases using SQL.
- Understanding and implementing different JOIN operations.
- Connecting multiple tables through primary and foreign keys.
- Writing nested queries and Common Table Expressions.
- Performing aggregations and grouped analysis.
- Translating business questions into SQL queries.
- Integrating SQLite with Python and Pandas.

## Author

**Emmanuel Gunga**

[GitHub Profile](https://github.com/sirgunga)

---

*Part of my ongoing journey in SQL, Python, and Data Analytics.*
