# Customer Behavior Data Analytics Project

This repository contains my completed end-to-end data analytics workflow exploring customer shopping behavior—moving from business problem definition and raw data preparation to database modeling, SQL analysis, and interactive visualization.

## Project Overview

The goal of this project is to translate raw customer data into clear, actionable business insights across four main stages:

- **Business Problem Definition:** Outlining the objectives, key questions, and scope of the analysis in a structured problem document.
- **Data Preparation, Modeling & EDA (Python):** Cleaning, transforming, and exploring the customer shopping dataset in Jupyter Notebook using `pandas`.
- **Database Integration & Analysis (PostgreSQL / SQL):** Loading the cleaned DataFrame into PostgreSQL (`customer_behavior` database) via `SQLAlchemy` and `psycopg2`, then writing SQL queries to analyze customer segments, subscription status, revenue contribution, and purchase drivers.
- **Visualization & Insights (Power BI):** Building an interactive dashboard featuring KPI cards (Number of Customers, Average Purchase Amount, Average Review Rating), subscription status slicers, and category-level revenue and sales breakdowns.

## Repository Contents

- `Business Problem Document.pdf` — Overview of the business problem statement and project objectives
- `customer_shopping_behavior.csv` — Raw dataset used for the analysis
- `Customer_Shopping_Behavior_Analysis-checkpoint.ipynb` — Jupyter Notebook for data cleaning, exploratory data analysis, and loading data into PostgreSQL
- `customer_behavior_sql_queries.sql` — SQL queries executed in pgAdmin 4 to extract business insights
- `customer_behavior_dashboard.pbix` — Interactive Power BI Desktop dashboard file

## Tech Stack

- **Language:** Python (Jupyter Notebook)
- **Libraries:** `pandas`, `SQLAlchemy`, `psycopg2-binary`
- **Database:** PostgreSQL 17, pgAdmin 4
- **BI & Visualization:** Power BI Desktop



