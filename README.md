# customer_behavior_analysis
End-to-end customer shopping behavior analysis of 3,900 transactions using Python, PostgreSQL and Power BI, covering spending patterns, customer segments, subscriptions and discount impact, with business recommendations.
# Customer Shopping Behavior Analysis

An end-to-end data analytics project that uses **Python, PostgreSQL and Power BI** to analyze customer shopping behavior and turn the findings into business recommendations.

![Dashboard Preview](dashboard/dashboard.png)

---

## Overview

This project analyzes transactional data from **3,900 purchases** across different product categories. The goal is to uncover insights into **spending patterns, customer segments, product preferences and subscription behavior** to guide strategic business decisions.

---

## Dataset

| Item | Details |
|------|---------|
| Rows | 3,900 |
| Columns | 18 |
| Customer demographics | Age, gender, location, subscription status |
| Purchase details | Item purchased, category, purchase amount, season, size, color |
| Shopping behavior | Discount applied, promo code used, previous purchases, frequency of purchases, review rating, shipping type |
| Missing data | 37 values in the Review Rating column |

---

## Tools & Technologies

- **Python** (pandas, Jupyter Notebook): data cleaning and exploratory analysis
- **PostgreSQL**: SQL analysis
- **Power BI**: interactive dashboard

---

## Steps

### 1. Exploratory Data Analysis and Cleaning (Python)
- **Data loading:** imported the dataset using pandas
- **Initial exploration:** used `df.info()` and `.describe()` to check the structure and summary statistics
- **Missing data:** checked for null values and filled missing Review Ratings with the **median rating of each product category**
- **Column standardization:** renamed columns to snake_case for readability
- **Feature engineering:**
  - created an `age_group` column by binning customer ages
  - created a `purchase_frequency_days` column from purchase data
- **Data consistency check:** found that `discount_applied` and `promo_code_used` were redundant and dropped `promo_code_used`
- **Database integration:** connected Python to PostgreSQL and loaded the cleaned DataFrame for SQL analysis

### 2. SQL Analysis (PostgreSQL)
Answered 10 key business questions:

1. **Revenue by gender:** male vs. female customers
2. **High-spending discount users:** customers who used discounts but still spent above the average
3. **Top 5 products by rating:** highest average review ratings
4. **Shipping type comparison:** average purchase amount for Standard vs. Express
5. **Subscribers vs. non-subscribers:** average spend and total revenue
6. **Discount-dependent products:** 5 products with the highest percentage of discounted purchases
7. **Customer segmentation:** New, Returning and Loyal customers based on purchase history
8. **Top 3 products per category:** most purchased products in each category
9. **Repeat buyers and subscriptions:** are customers with more than 5 purchases more likely to subscribe?
10. **Revenue by age group:** total revenue contribution of each age group

All queries are in [`queries.sql`](queries.sql).

### 3. Dashboard (Power BI)
Built an interactive dashboard to present the insights visually.

---

## Dashboard

The Power BI dashboard includes:

- **KPI cards:** number of customers, average purchase amount, average review rating
- **Charts:** customers by subscription status, revenue by category, sales by category, revenue by age group, sales by age group
- **Filters:** subscription status, gender, category, shipping type

File: [`dashboard/customer_behavior_dashboard.pbix`](dashboard/customer_behavior_dashboard.pbix) (open with Power BI Desktop)

---

## Business Recommendations

- **Boost subscriptions:** promote exclusive benefits for subscribers
- **Customer loyalty programs:** reward repeat buyers to move them into the "Loyal" segment
- **Review discount policy:** balance sales boosts with margin control
- **Product positioning:** highlight top-rated and best-selling products in campaigns
- **Targeted marketing:** focus efforts on high-revenue age groups and express-shipping users

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/customer-behavior-analytics.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. Open `customer_behavior.ipynb` in Jupyter and run all cells. Replace `YOUR_PASSWORD` with your own PostgreSQL password.
4. Run the SQL queries in `queries.sql` in PostgreSQL.
5. Open the `.pbix` file in Power BI Desktop, or view `dashboard.png`.

---

## Repository Structure

```
├── README.md
├── customer_behavior.ipynb
├── queries.sql
└── dashboard/
    ├── customer_behavior_dashboard.pbix
    └── dashboard.png
```

---

## Author

**YOUR NAME**
MSc Business Analytics, University of Greenwich
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)
