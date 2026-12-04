SQL Data Analytics Project
SQL Server | Exploratory Data Analysis | Advanced Analytics | Reporting

A hands-on SQL analytics project built on the Gold layer of my first data warehouse project. Using the warehouse's sales star schema, I explore the data, answer business questions, identify trends and customer/product segments, and create reusable reporting views.

This is the second project in my data engineering learning path. The focus here moves from building and preparing a data warehouse to using SQL to analyse the data it contains.
Project Objectives
- Explore the database, tables, dimensions, measures, and date coverage.
- Analyse sales, customers, products, and performance using SQL.
- Identify trends, rankings, cumulative results, and contribution to total sales.
- Segment customers and products using business rules.
- Build reusable customer and product reports as SQL views.
- Validate results and understand data-quality considerations before drawing conclusions.
Data Model
The project uses the prepared Gold layer in the DataWarehouseAnalytics database. It contains a sales fact table and two dimensions arranged in a star schema.
Table	Type	Grain / Description
gold.fact_sales	Fact	One product line on an order; contains sales, quantity, price, and order dates.
gold.dim_customers	Dimension	One row per customer; includes customer details and demographics.
gold.dim_products	Dimension	One row per product; includes product, category, and cost details.


Dataset scale: 60,398 sales lines, 18,484 customers, and 295 products. The sales history runs from December 2010 to January 2014.
Analysis Workflow
The work is organised into 13 SQL scripts across three stages:
Stage	Scripts	What I analyse
Exploratory Data Analysis	01–`06`	Database and dimension exploration, date ranges, key metrics, magnitude analysis, and rankings.
Advanced Analytics	07–`11`	Trends over time, cumulative totals, performance comparisons, part-to-whole analysis, and segmentation.
Reporting	12–`13`	Customer and product reports saved as reusable views.


SQL Concepts Applied
SELECT, WHERE, DISTINCT, JOIN, GROUP BY, HAVING, aggregate functions, subqueries, CTEs, CASE WHEN, date functions, window functions (RANK, LAG, SUM() OVER), and CREATE VIEW.
Key Findings
A few findings from the analysis:
- Bikes account for approximately 96.46% of total revenue.
- 2013 was the strongest sales year, with approximately $16.34 million in sales.
- 165 of 295 products recorded no sales in the analysed period.
- The customer segmentation identified 1,655 VIP customers, representing about 9% of customers and contributing approximately 37% of revenue.
These findings are interpreted alongside data limitations, including 19 sales lines with missing order dates and incomplete first and last periods. Partial periods are not treated as directly comparable to full years or months.
Tools & Technologies
- Database: Microsoft SQL Server 2022+
- Language: T-SQL
- IDE: SQL Server Management Studio (SSMS)
- Data modelling: Star schema (fact and dimension tables)
- Version control: Git and GitHub
Repository Structure
sql-data-analytics-project/
│
├── 00_setup/                 # Database setup resources
├── 01_datasets/              # Source CSV files and database backup
├── 02_docs/                  # Project notes, roadmap, and documentation
├── 03_scripts/
│   ├── 00_init_database.sql  # Create and load the analytics database
│   ├── 01_database_exploration.sql
│   ├── 02_dimensions_exploration.sql
│   ├── 03_date_range_exploration.sql
│   ├── 04_measures_exploration.sql
│   ├── 05_magnitude_analysis.sql
│   ├── 06_ranking_analysis.sql
│   ├── 07_change_over_time_analysis.sql
│   ├── 08_cumulative_analysis.sql
│   ├── 09_performance_analysis.sql
│   ├── 10_part_to_whole_analysis.sql
│   ├── 11_data_segmentation.sql
│   ├── 12_report_customers.sql
│   └── 13_report_products.sql
│
└── README.md
Folder and script names may be adjusted to match the final repository contents.
Getting Started
1. Install SQL Server 2022 or newer and SQL Server Management Studio.
2. Restore the DataWarehouseAnalytics database backup, or run 03_scripts/00_init_database.sql to create and load the database from the CSV files.
3. If using the initialization script, update the CSV file paths to match your local folders before running it.
4. Execute scripts 01 to 13 in order and review the results.
Note: The initialization script recreates the DataWarehouseAnalytics database. Back up any existing database with that name before running it. DATETRUNC() also requires SQL Server 2022 or newer.

Learning Outcomes
Through this project, I am developing practical skills in SQL-based data exploration, analytical thinking, aggregations, joins, window functions, CTEs, customer and product segmentation, report development, and data validation.
Acknowledgements
This project follows the learning structure and guidance of Data With Baraa's SQL Exploratory Data Analysis and Advanced Data Analytics projects. The dataset, project approach, and learning materials are credited to the original creator.
- SQL Exploratory Data Analysis Project
- Advanced Data Analytics Project
- Original GitHub Repository
About Me
Oyeniyi Adedoyin Emmanuel
Pharmacist | UX/Product Designer | Aspiring Data Engineer
Lagos, Nigeria

I am a University of Lagos Pharmacy graduate with experience in healthcare, pharmaceutical operations, user research, and digital product design. I am currently building practical skills in SQL, data engineering, and analytics, with a particular interest in applying data and technology to healthcare and other real-world problems.
- LinkedIn: (https://www.linkedin.com/in/oyeniyi-adedoyin-3959ba123/)
- GitHub: https://github.com/adedoyin899
