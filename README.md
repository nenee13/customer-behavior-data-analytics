# Customer Behavior Data Analytics Project

This repository contains my end-to-end data analytics workflow exploring customer behavior—moving from raw data preparation and database modeling to SQL analysis and visualization.

> **Status:** Work in progress. I am currently building and testing the data pipeline in Jupyter Notebook and PostgreSQL; the full notebooks, SQL queries, dashboard will be uploaded next.

## Project Overview

The goal of this project is to translate raw customer data into clear, actionable business insights through four main stages:

- **Data Preparation, Modeling & EDA (Python):** Cleaning, transforming, and exploring the dataset in Jupyter Notebook using `pandas`.
- **Database Integration & Analysis (PostgreSQL / SQL):** Loading the cleaned DataFrame into PostgreSQL (`customer_behavior` database) via `SQLAlchemy` and `psycopg2`, then writing SQL queries to analyze customer segments, loyalty, and purchase drivers.
- **Visualization & Insights (Power BI):** Building an interactive dashboard to highlight key trends, patterns, and metrics.

## Tech Stack

- **Language:** Python (Jupyter Notebook)
- **Libraries:** `pandas`, `SQLAlchemy`, `psycopg2-binary`
- **Database:** PostgreSQL 17, pgAdmin 4
- **BI & Visualization:** Power BI

## Planned Repository Structure

- `*.ipynb` — Data cleaning, exploratory data analysis, and PostgreSQL loading notebook
- `*.sql` — SQL queries for customer behavior analysis
- `*.pbix` — Power BI dashboard file

