# Fall 2026 Integrated Analytics Project

## Project Overview

This project integrates concepts learned during the Fall 2026 semester of the M.S. in Data Science and Analytics program at Georgia State University.

Using historical U.S. airline routes and fares data, the project explores relationships between airfare pricing, passenger demand, airline competition, and route characteristics.

The project combines skills from four courses:

- Data Programming for Analytics
- Data Management for Analytics
- Statistical Foundations for Analytics
- Communicating with Data

The analysis will use Databricks and SQL for data management, Python for exploratory and statistical analysis, and Streamlit for interactive data visualization and communication of findings.

## Business Problem

How can airlines use historical airfare, passenger demand, and market competition data to better understand pricing strategies and route performance while considering the impact on travelers?

## Dataset

Kaggle dataset URL: [US Airline Flight Routes and Fares](https://www.kaggle.com/datasets/amitzala/us-airline-flight-routes-and-fares/data)

This project uses the US Airline Flight Routes and Fares dataset, which contains historical information about airline routes, fares, and passenger volumes within the United States from 1993 to 2024.

## Research Questions

1. How have average airfares and passenger volumes changed over time across the United States?
2. What is the relationship between airline market share and average airfare?
3. How do flight distance and passenger volume relate to airfare differences across routes?
4. Which airline markets have relatively higher or lower fares, and how might these differences affect travelers?

## Data Management Approach

Databricks and SQL will be used to explore and manage the dataset, including:

- Examining the dataset structure and data quality.
- Identifying missing values and potential inconsistencies.
- Using SQL queries to investigate airfare, passenger demand, airline competition, and route characteristics.
- Applying SQL aggregation techniques to summarize and compare airfare, passenger demand, and route characteristics.

The SQL analysis will be documented in sql_analysis.ipynb.

## Statistical Methods

Python will be used to perform exploratory data analysis and investigate statistical relationships within the dataset.

Potential methods include:

- Descriptive statistics to summarize airfare and passenger volume distributions.
- Correlation analysis to examine relationships between numerical variables.
- Statistical comparisons to investigate differences across airline markets.
- Regression analysis to explore factors associated with airfare variation.

The Python analysis will be documented in analysis.py.

## Dashboard Features

An interactive Streamlit dashboard will communicate the analytical findings from an airline business perspective while considering implications for travelers.

Potential features include:

- Historical airfare and passenger demand trends.
- Airline market share and airfare comparisons.
- Route distance and airfare relationships.
- Interactive filters for exploring airlines, routes, and time periods.
- Key findings and business insights.

The dashboard will be developed in dashboard.py.

## Key Findings

To be completed following the analysis.

## Reproducing the Project

Instructions for reproducing the project will be finalized as development progresses.

### Databricks Notebook

The sql_analysis.ipynb notebook will contain the SQL-based data exploration and analysis performed using Databricks.

### Statistical Analysis

The analysis.py file will contain the Python-based exploratory and statistical analysis.

### Streamlit Dashboard

The dashboard.py file will contain the interactive Streamlit dashboard used to communicate the analytical findings.
