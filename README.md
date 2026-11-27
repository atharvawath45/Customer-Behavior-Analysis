🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project that turns raw retail purchase data into business insights using Python, PostgreSQL (SQL) and Power BI.

Show Image Show Image Show Image

📌 Project Overview

A fashion retailer has data on 3,900 customer purchases but does not know who its best customers are, whether discounts and subscriptions work, or which products to promote. This project cleans the data, stores it in a database, answers 10 business questions with SQL, and presents the results in an interactive dashboard.

🎯 Objectives
Clean and prepare the raw customer data
Load the data into PostgreSQL
Answer 10 business questions using SQL
Build an interactive Power BI dashboard
Share findings and practical recommendations

🧰 Tech Stack
Tool	Purpose
Python (Pandas)	Data cleaning and feature creation
Jupyter Notebook	Running and documenting the steps
SQLAlchemy + psycopg2	Connecting Python to PostgreSQL
PostgreSQL	Storing the data and running SQL queries
Power BI + DAX	Dashboard and KPI measures

🔄 Workflow
Raw CSV  →  Clean in Python  →  Load into PostgreSQL  →  Analyse with SQL  →  Visualise in Power BI
📂 Repository Structure
├── Customer_shopping_behavior_Analysis.ipynb   # Data cleaning + loading into PostgreSQL
├── customer_behavior.sql                       # 10 SQL analysis queries
├── customer_behavior_pbi.pbix                  # Power BI dashboard
├── Customer_Shopping_Behavior_Project_Report.docx  # Full project report
└── README.md

The source file customer_shopping_behavior.csv (3,900 rows, 18 columns) should be placed in the project folder before running the notebook.

🧹 Data Cleaning Steps
Loaded the CSV and inspected it with df.info()
Filled 37 missing Review Rating values with the median rating of each product category
Standardised column names (lowercase, underscores)
Created an aged_groups column (Young Adult 18-31, Adult 32-44, Middle-aged 45-57, Senior 58-70)
Created purchasing_frequency_days from the purchase frequency text
Dropped promo_code_used (duplicate of discount_applied)
Loaded the final table (3,900 rows, 19 columns) into PostgreSQL

❓ SQL Questions Answered
#	Question
1	Total revenue from male vs. female customers
2	Customers who used a discount but still spent above average
3	Top 5 products by average review rating
4	Average purchase: Standard vs. Express shipping
5	Do subscribers spend more?
6	Top 5 products with the highest share of discounted purchases
7	Customer segments: New, Returning, Loyal
8	Top 3 most purchased products in each category
9	Are repeat buyers more likely to subscribe?
10	Revenue contribution of each age group

SQL concepts used: aggregation, subqueries, CASE WHEN, CTEs and window functions (ROW_NUMBER() OVER (PARTITION BY ...)).

📊 Power BI Dashboard
KPI cards: Total Customers, Average Purchase Amount, Average Review Rating
Filters: Subscription Status, Gender, Category, Shipping Type
Charts: Revenue and Sales by Category, Revenue and Sales by Age Group, % of Customers by Subscription Status


🔍 Key Findings
Revenue: $233,081 in total; average purchase $59.76; average rating 3.75 / 5
Gender: Men generate 68% of revenue, but only because there are more male customers. Average spend is almost equal ($59.54 vs $60.25)
Subscriptions: Subscribers do not spend more ($59.49 vs $59.87). Only 27% of customers are subscribed, and repeat buyers are no more likely to subscribe
Discounts: 43% of purchases use a discount; half of discount users still spend above average
Loyalty: 79.9% of customers are Loyal, but only 2.1% are New
Categories: Clothing leads with 45% of revenue; Outerwear is only 8%
Age: All four age groups contribute 24-27% of revenue each

💡 Recommendations
Attract more new and female customers
Redesign the subscription program with real member benefits
Use discounts more selectively
Grow the Outerwear category
Promote top-rated products (Gloves, Sandals, Boots)

▶️ How to Run
Install requirements:
bash
pip install pandas sqlalchemy psycopg2-binary
Create a PostgreSQL database named customer_behavior.
Set your database credentials as environment variables (do not hard-code your password):
bash
export PG_USER=postgres
export PG_PASSWORD=your_password
Run Customer_shopping_behavior_Analysis.ipynb to clean the data and create the customer table.
Run the queries in customer_behavior.sql in pgAdmin.
Open customer_behavior_pbi.pbix in Power BI Desktop and point it to your PostgreSQL database.

⚠️ Limitations
No purchase dates, so trends over time cannot be analysed
No cost or profit data, so the analysis is revenue-based
Results show patterns, not proven cause and effect

🚀 Future Improvements
RFM (Recency, Frequency, Monetary) customer scoring
K-Means customer clustering
A model to predict subscription likelihood
Publish the dashboard with scheduled refresh


👤 Author
Atharva Wath
