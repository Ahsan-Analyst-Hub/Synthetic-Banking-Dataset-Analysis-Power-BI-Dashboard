# Synthetic Banking Dataset Analysis & Power BI Dashboard

<img width="1353" height="768" alt="Image" src="https://github.com/user-attachments/assets/5ff43968-e361-4f44-813d-2634a7fd5c0b" />

## Overview
This project demonstrates an end-to-end banking data analytics workflow using SQL and Power BI. A
synthetic banking dataset containing three core tables — Customers, Accounts, and Transactions — was
used to perform data cleaning, data modeling, and business analysis.

The cleaned and transformed data was combined into a unified table called Combined Banking Dataset,
which was later imported into Power BI for KPI development, DAX calculations, and interactive dashboard
creation.

## Project Objective
The primary objective of this project is to:

- Perform SQL-based data cleaning and transformation on banking datasets.
- Build relational data models between banking tables.
- Create a consolidated banking dataset for reporting and analysis.
- Design business-focused KPIs using DAX measures in Power BI.
- Develop interactive dashboards to monitor banking operations and customer insights.
- Demonstrate practical skills in SQL, data analytics, data visualization, and business intelligence.

## Dataset Description

The project uses a synthetic banking database consisting of the following tables:
### 1. Customers Table

Contains customer-related information such as:
- Customer ID
- Customer Name
- Gender
- Age
- Contact Details
- Customer Demographics

### 2. Accounts Table

Contains account-level information including:
- Account ID
- Customer ID
- Account Type
- Currency
- Account Balance
- Account Status

### 3. Transactions Table

Contains transaction-related information such as:
- Transaction ID
- Account ID
- Transaction Date
- Transaction Amount
- Transaction Type
- Monthly Transaction Activity

## Problem Statement

Banks generate large amounts of transactional and customer data daily. However, raw data often exists in
multiple disconnected tables and may contain inconsistencies, missing values, or duplicate records.

The challenge of this project was to:

- Clean and standardize the raw banking data.
- Build proper relationships between multiple banking tables.
- Create a single analytical dataset for reporting.
- Generate meaningful KPIs to support banking decision-making.
- Visualize customer behavior, account performance, and transaction trends using Power BI.

This project addresses these challenges by using SQL for data preparation and Power BI for business
intelligence reporting.

## Tools & Technologies Used
- #### SQL: Data cleaning, transformation, joins, and modeling
- #### Power BI: Dashboard creation and visualization
- #### DAX: KPI and measure calculations
- #### Synthetic Banking Dataset: Source data for analysis

## SQL Data Preparation Process

The following steps were completed using SQL:

### Step 1: Data Cleaning
- Removed duplicate records.
- Handled missing and null values.
- Standardized column formats.
- Validated transaction and account data.

### Step 2: Data Modeling
- Established relationships between:
- Customers Table
- Accounts Table
- Transactions Table
- Used primary and foreign keys for accurate joins.

### Step 3: Data Transformation
- Created calculated fields.
- Standardized transaction amounts.
- Categorized customer age groups.
- Prepared monthly transaction summaries.

### Step 4: Combined Banking Dataset Creation

A new consolidated table called:
- Combined_Banking_Dataset

was created by joining all three tables together.
This combined dataset was optimized for reporting and Power BI analysis

## Power BI Dashboard Development

The combined dataset was imported into Power BI for interactive dashboard development.

## Steps Taken to Create Dashboard
### 1. Import Data into Power BI
- Imported the combined banking dataset from SQL.
- Validated relationships and data types.
### 2. Data Modeling in Power BI
- Verified table relationships.
- Optimized fields for reporting.
- Created calculated columns where required.
### 3. DAX Measure Creation

Several DAX measures were created to generate KPIs and business insights.

Examples include:
- Total Transaction Amount
- Account Balance
- Customer Count
- Inactive Accounts
- Monthly Transaction Trends
- Account Type Distribution
- Customer Age Group Analysis

### 4. Dashboard Design

Interactive visuals and charts were created to display:
- Monthly transaction amounts
- Account balances by account type
- Customer counts by gender
- Number of customers by age group
- Currency distribution
- Inactive account trends
- Transaction activity by month

### 5. KPI Reporting

Core banking KPIs were developed to support:
- Customer analysis
- Account monitoring
- Financial trend analysis
- Transaction performance tracking
- Banking operations reporting

## Dashboard Features

### Core Banking KPI Dashboard

The dashboard includes:
- Total transaction analysis
- Monthly transaction trends
- Account balance monitoring
- Inactive account tracking
- Account type analysis

### Special Banking KPI Dashboard

Additional insights include:
- Customer gender distribution
- Customer age group analysis
- Currency usage by customer groups
- Account type distribution
- Monthly balance analysis

## Key Insights Generated

Using SQL and Power BI, the project provides insights into:
- Customer demographics
- Transaction behavior
- Banking activity trends
- Account performance
- Monthly financial movement
- Inactive account monitoring

## Learning Outcomes

This project demonstrates practical experience in:
- SQL querying and joins
- Data cleaning and transformation
- Relational database modeling
- Power BI dashboard development
- DAX calculations and KPI creation
- Business intelligence reporting
- Data visualization techniques

## Repository Structure

<img width="463" height="221" alt="Image" src="https://github.com/user-attachments/assets/5a2ca6f7-8998-439b-b811-ff0e939bf113" />

## Possible Future Improvements

Potential future enhancements include:
- Real-time banking data integration
- Advanced fraud detection analysis
- Customer churn prediction
- Predictive financial analytics
- Machine learning integration
- Automated reporting pipelines

---

# 📷 Dashboard Preview

<img width="679" height="394" alt="Image" src="https://github.com/user-attachments/assets/4f6c27c6-8404-4fec-a6b0-e11bd24309cc" />
<img width="679" height="394" alt="Image" src="https://github.com/user-attachments/assets/85c66556-620d-47f2-81f0-42a37c3571d4" />

---

## Conclusion

This project showcases a complete banking analytics workflow from raw relational datasets to business
intelligence dashboards.

By combining SQL for data preparation and Power BI for visualization, the project delivers meaningful
banking KPIs and interactive dashboards that support analytical decision-making.

It highlights practical skills in database management, data analytics, and business intelligence reporting
using industry-standard tools.

## Author
- Ahsan ul haq

## License
- This project is intended for educational and portfolio purposes.
