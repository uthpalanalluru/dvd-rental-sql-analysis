# DVD Rental SQL Analysis — PostgreSQL

A data analysis portfolio project built with PostgreSQL,
answering real business questions using the DVD Rental 
dataset. Built to demonstrate Data Analyst SQL skills 
for job applications.

## About the Dataset
The DVD Rental database is a sample PostgreSQL database 
representing a DVD rental store. It contains 15 tables 
including customers, films, actors, rentals, payments, 
inventory and stores.

## Skills Demonstrated
- Complex CTEs (Common Table Expressions)
- Chained CTEs where one builds on another
- Window Functions — RANK, DENSE_RANK, ROW_NUMBER
- PARTITION BY for group level calculations
- LAG and LEAD for trend analysis
- Multi table JOINs across 4+ tables
- Aggregate functions — SUM, COUNT, AVG
- Date functions — DATE_TRUNC for monthly analysis

## Business Questions Answered

| File | Business Question | Concepts |
|---|---|---|
| 01_cte_top_customers | Who are top 5 customers by revenue? | CTE, SUM, percentage |
| 02_cte_category_analysis | Which categories perform above average? | Chained CTEs, AVG |
| 03_cte_top_actors | Which actors appear in most rented films? | CTE, RANK |
| 04_window_customer_ranking | Top 3 spenders per store? | PARTITION BY, RANK |
| 05_window_film_ranking | Top 3 films per rating category? | ROW_NUMBER, RANK, DENSE_RANK |
| 06_window_lag_lead | How do customer rentals trend monthly? | LAG, LEAD, DATE_TRUNC |

## How to Run

1. Install PostgreSQL (v14 or higher)
   Download from: https://www.postgresql.org/download/

2. Download the DVD Rental database:
   Follow this official tutorial to download and load 
   the dataset into PostgreSQL:
   https://www.postgresqltutorial.com/postgresql-getting-started/postgresql-sample-database/

3. Connect to your database:
   Open psql and connect to your dvdrental database

4. Run any query file:
   Copy and paste any query from the queries folder 
   into psql and press Enter to see results

## Key Learnings
- CTEs make complex queries readable by breaking them 
  into named steps
- Window functions add calculated columns without 
  collapsing rows like GROUP BY
- PARTITION BY restarts calculations for each group
- LAG and LEAD enable month over month trend analysis 
  without self JOINs

## Author
Uthpalanalluru| Aspiring Data Analyst
Connecticut, USA
📧 uthpala.nalluru@gmail.com

---
*This project was built as part of a self-directed 
PostgreSQL learning journey targeting Data Analyst roles.*