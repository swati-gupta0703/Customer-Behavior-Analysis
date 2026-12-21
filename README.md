# ShopSense: Customer Shopping Behavior Analysis

An end-to-end data analysis project on customer shopping data using **Python, SQL Server and Power BI**.

## Problem
A retail store wants to understand how its customers shop. Who spends more? Do discounts and subscriptions really help? Which products sell best?

## Dataset
- 3,900 customer records and 18 columns
- Main columns: Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Previous Purchases, Frequency of Purchases

## Tools Used
| Tool | Used for |
|------|----------|
| Python (Pandas), Jupyter Notebook | Data cleaning and new columns |
| SQL Server | 10 business questions |
| Power BI | Interactive dashboard |

## Steps
**1. Data cleaning (Python)**
- Checked the data with info(), describe() and isnull().
- Filled 37 missing Review Ratings with the median of each category.
- Cleaned the column names.
- Created `age_groups` (4 groups) and `purchase_frequency_days` columns.
- Removed `promo_code_used` because it was the same as `discount_applied`.
- Loaded the clean data into SQL Server.

**2. SQL analysis**

Answered 10 questions, for example: revenue by gender, top rated products, discount rate by product, customer segments (New, Returning, Loyal), top 3 products in each category and revenue by age group.

**3. Dashboard (Power BI)**

![Dashboard](Customer_Behavior_Dashboard.png)

## Key Insights
- Male customers bring more revenue ($157,890 vs $75,191) because there are more male customers. The average spend is almost the same (about $60).
- Subscribers do not spend more. Average spend is $59.49 for subscribers and $59.87 for non-subscribers.
- Clothing is the top category with $104,264 revenue.
- About 80% of customers are loyal (more than 10 previous purchases).
- Discounts do not increase the purchase amount.
- Top rated product: Gloves (3.86). Highest discount rate: Hat (50%).

## Recommendations
- Review the subscription program, because it does not increase spending.
- Focus marketing on Clothing and Accessories.
- Use discounts carefully.
- Reward loyal customers to keep them.

## Project Files
- `Customer behaviour analysis .ipynb` - data cleaning in Python
- `CustomerBehavior.sql` - SQL queries
- `Customer_behavior.pbix` - Power BI dashboard
- `customer_shopping_behavior.csv` - dataset

## Author
Swati Gupta - B.Tech CSE, Brainware University
