Customer Behavior Analysis
An end-to-end data analytics project examining 3,900 customer purchase records across 50 US states to uncover buying patterns, evaluate discount and subscription effectiveness, and identify revenue growth opportunities using Python, PostgreSQL, and Power BI[cite: 1, 3].

Table of Contents
Project Overview
Tech Stack & Workflow
Dataset Summary
Data Cleaning & Preparation
SQL Business Analysis
Power BI Dashboard
Key Findings
Business Recommendations
Limitations & Future Scope
How to Run This Project
Project Overview
Retail stores generate vast amounts of transactional data, yet raw records rarely provide clear direction on their own[cite: 3]. This project transforms raw purchase records from a retail fashion store (selling Clothing, Footwear, Outerwear, and Accessories) into actionable business insights[cite: 3].

##Core Business Questions Addressed:

Who are our highest-value customer segments by gender, age, and loyalty[cite: 3, 9, 12, 14]?
Do discounts actually drive higher order values, or are they eroding margins[cite: 3, 9]?
Does the current subscription model increase customer spending[cite: 3, 11]?
Which product categories and individual items drive revenue and customer satisfaction[cite: 3, 10, 13, 16]?
Tech Stack & Workflow
Tool / Technology	Purpose
*Python (Pandas)	Data inspection, missing value imputation, feature engineering, and column standardization[cite: 4, 6, 7].
*Jupyter Notebook	Interactive development and documentation of the ETL pipeline[cite: 4].
*SQLAlchemy & psycopg2	Connecting Python to PostgreSQL to load cleaned data programmatically[cite: 4, 8].
*PostgreSQL & pgAdmin	Storing the customer table and executing 10 analytical SQL queries[cite: 4, 8].
*Power BI & DAX	Building an interactive dashboard with dynamic KPI cards, slicers, and visual breakdowns[cite: 4, 15].
Dataset Summary
The dataset consists of 3,900 rows (one per purchase) and 18 original attributes spanning 25 products across 4 categories[cite: 5].

Total Revenue: $233,081[cite: 5]
Average Purchase Amount: $59.76[cite: 5]
Average Review Rating: 3.75 / 5.0[cite: 5]
Customer Demographics: Ages 18–70 (Avg: 44) | 68% Male (2,652), 32% Female (1,248)[cite: 5]
Subscription Rate: 27% Subscribed (1,053) vs. 73% Non-Subscribed (2,847)[cite: 5, 11]
Discount Usage: 43% of purchases (1,677) used a discount[cite: 5]
Data Cleaning & Preparation
Performed in Python (Pandas) prior to loading into PostgreSQL:

Missing Value Imputation: Filled 37 missing values in Review Rating (<1% of records) using the median rating of each respective product Category to avoid skew from outliers[cite: 6].
Column Standardization: Converted all column headers to snake_case (e.g., Purchase Amount (USD) 
→
 purchase_amount) for cleaner SQL querying[cite: 6, 7].
Feature Engineering: Created aged_groups using quartile binning (pd.qcut) to segment buyers into Young Adult (18–31), Adult (32–44), Middle-aged (45–57), and Senior (58–70)[cite: 7]. Mapped purchase frequencies to numerical day intervals (purchasing_frequency_days)[cite: 7].
Deduplication: Dropped promo_code_used as it contained redundant boolean values identical to discount_applied[cite: 7].
Database Ingestion: Exported the cleaned 19-column DataFrame into the customer_behavior PostgreSQL database (customer table) via SQLAlchemy[cite: 7, 8].
SQL Business Analysis
Ten business questions were answered in PostgreSQL utilizing aggregations, subqueries, Common Table Expressions (CTEs), CASE WHEN logic, and window functions (ROW_NUMBER())[cite: 9, 10, 11, 12, 13, 20]:

Revenue by Gender: Male customers generate 68% of revenue ($157,890 vs. $75,191), though average spend per order is virtually identical ($59.54 Male vs. $60.25 Female)[cite: 9].
High-Spending Discount Users: Out of 1,677 discounted orders, 839 (50%) still spent above the store average of $59.76[cite: 9].
Top 5 Rated Products:loves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), and Handbag (3.78)[cite: 10].
Shipping Type Comparison: Express shipping orders average $60.48 compared to $58.46 for Standard shipping[cite: 10].
Subscriber vs. Non-Subscriber Spend:Subscribers average $59.49 per order ($62,645 total), slightly trailing non-subscribers at $59.87 ($170,436 total)[cite: 11].
Most Discount-Dependent Products: Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), and Pants (47.37%)[cite: 11].
Customer Loyalty Segmentation:79.9% Loyal** (>10 prior purchases), 18.0% Returning (2–10 purchases), and 2.1% New (1 purchase)[cite: 12].
Top 3 Products per Category:Identified top sellers within Clothing (Blouse, Pants, Shirt), Accessories (Jewelry, Belt, Sunglasses), Footwear (Sandals, Shoes, Sneakers), and Outerwear (Jacket, Coat) using window functions[cite: 13].
Repeat Buyer Subscription Rate:Among 3,476 repeat buyers (>5 purchases), only 27.6% are subscribed—matching the overall store average[cite: 13]. 10.Revenue by Age Group:Balanced contribution across all brackets—Young Adult ($62,143 / 26.7%), Middle-aged ($59,197 / 25.4%), Adult ($55,978 / 24.0%), and Senior ($55,763 / 23.9%)[cite: 14].
Power BI Dashboard
An interactive single-page report (1920x1080) connected directly to PostgreSQL:

DAX Measures: Total Customers, Average Purchase Amount, and Average Review Rating[cite: 15].
Interactive Slicers: Filter dynamically by Subscription Status, Gender, Category, and Shipping Type[cite: 15].
Visualizations:
Donut chart comparing Subscribed (27%) vs. Non-Subscribed (73%) customers[cite: 15, 16].
Column & bar charts breaking down Revenue and Sales Volume by Category and Age Group[cite: 15].
Note: Add your dashboard screenshot to the repository (e.g., assets/dashboard.png) and link it here: ![Power BI Dashboard](assets/dashboard.png)[cite: 15]

Key Findings
Flat Average Order Value (~$60): Average spend remains remarkably consistent across gender, age, shipping method, and subscription status—meaning revenue growth depends on customer acquisition and purchase frequency rather than basket size[cite: 17].
High Retention, Low Acquisition: Nearly 80% of buyers are loyal repeat customers, but only 2.1% are new shoppers[cite: 12, 17].
Underperforming Subscription Model: Subscribers do not spend more per transaction, and repeat buyers are no more likely to subscribe than general shoppers[cite: 17].
Margin Leakage from Discounts: 43% of all purchases involve a discount, and half of those buyers would have spent above average regardless[cite: 9, 17].
Category Concentration: Clothing ($104,264) and Accessories ($74,200) drive 75% of total revenue, while Outerwear accounts for only 8% ($18,524)[cite: 16, 17].
Business Recommendations
Prioritize New & Female Customer Acquisition: Launch targeted marketing campaigns and referral incentives aimed at women (currently 32% of the base) and first-time buyers[cite: 18].
Revamp Subscription Perks: Introduce tangible value—such as free Express shipping, early access, or member-only pricing—and market directly to the 2,518 unsubscribed repeat buyers[cite: 18].
Target Discounts Strategically: Scale back blanket discounting on high-demand items (like Hats and Sneakers) and reserve promo codes for cart-abandonment or low-frequency segments[cite: 18].
Expand Outerwear & Cross-Sell: Increase Outerwear product variety ahead of Fall/Winter and bundle items with top-performing Clothing products[cite: 18].
Highlight Top-Rated Items: Feature high-satisfaction products (Gloves, Sandals, Boots) in email campaigns and homepage banners to boost conversion[cite: 18].
Limitations & Future Scope
Absence of transaction timestamps prevents time-series seasonality or monthly growth analysis[cite: 19].
Lack of COGS/cost data restricts analysis to top-line revenue rather than net profit margins[cite: 19].
Future Scope:
Implement RFM (Recency, Frequency, Monetary) scoring and K-Means Clustering for behavioral segmentation[cite: 19].
Train a classification model to predict customer subscription propensity[cite: 19].
Publish the dashboard to Power BI Service with automated refresh schedules[cite: 19].
