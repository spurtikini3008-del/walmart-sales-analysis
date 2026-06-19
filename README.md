# Walmart Sales Data Analysis

#Project Overview

This project analyzes Walmart sales data using Python and PostgreSQL to uncover sales patterns, business trends, and factors affecting store performance.

The project involves data cleaning, exploratory data analysis (EDA), SQL analysis, visualization, and year-over-year growth analysis to generate actionable business insights.

#Objectives

- Clean and transform raw sales data
- Analyze sales performance across stores and departments
- Identify monthly and yearly sales trends
- Compare holiday and non-holiday sales
- Perform Year-over-Year (YoY) growth analysis
- Generate business insights using SQL and Python

#Dataset

The project uses three datasets:

#train.csv
Contains weekly sales information.

#stores.csv
Contains store type and store size information.

#features.csv
Contains additional factors such as:

- Temperature
- Fuel Price
- CPI
- Unemployment
- Holiday information

# Tools & Technologies Used

#Python Libraries

- Pandas
- NumPy
- Matplotlib

#Database

- PostgreSQL (pgAdmin)

#Environment

- Jupyter Notebook

### Version Control

- GitHub


#Project Workflow

1. Data Loading

Imported:

- train.csv
- stores.csv
- features.csv

2. Data Cleaning

Performed:

- Missing value check
- Duplicate value check
- Date conversion
- Feature engineering

3. Exploratory Data Analysis (EDA)

Analyzed:

- Total sales
- Top-performing stores
- Top-performing departments
- Monthly sales trends
- Yearly sales trends
- Holiday vs Non-holiday sales

4. SQL Analysis

Performed SQL queries to:

- Calculate total sales
- Identify top stores
- Identify top departments
- Analyze yearly trends
- Analyze monthly trends
- Compare holiday sales
- Perform table joins for additional insights

5. Year-over-Year Growth Analysis

Calculated annual sales growth percentage to identify performance changes over time.

#Visualizations

The project includes the following visualizations:

- Monthly Sales Trend
- Yearly Sales Trend
- Top 10 Stores
- Top 10 Departments
- Holiday vs Non-Holiday Sales
- Year-over-Year Growth Analysis

#Key Business Insights

- Identified the highest-performing stores.
- Identified the highest-performing departments.
- Sales varied significantly during holiday periods.
- Certain months generated higher revenue than others.
- Store type influenced overall sales performance.
- Economic factors such as unemployment showed relationships with sales trends.

#Future Improvements

- Build an interactive Power BI dashboard
- Add sales forecasting models
