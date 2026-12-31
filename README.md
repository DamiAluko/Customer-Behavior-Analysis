# Customer Shopping Behaviour Analysis

## Overview

This project analyses 3,900 retail purchases to understand spending patterns, customer segments, product preferences and subscription behaviour. It covers the full workflow: data cleaning in Python, business analysis in SQL, a Power BI dashboard, a written report and a presentation.

## Dataset

- **Size:** 3,900 rows and 18 columns
- **Customer details:** age, gender, location, subscription status
- **Purchase details:** item, category, amount, season, size, colour
- **Shopping behaviour:** discounts, promo codes, previous purchases, purchase frequency, review rating, shipping type
- **Data quality:** 37 missing review ratings

## Tools

| Task | Tool |
|---|---|
| Data cleaning and EDA | Python (pandas) |
| SQL analysis | PostgreSQL (can be adapted for MySQL or SQL Server) |
| Dashboard | Power BI |
| Presentation | Gamma |

## Steps

1. **Load the data** into Python using pandas.
2. **Explore the data** with `df.info()` and `df.describe()`.
3. **Clean the data:** fill missing ratings with the median for each product category, rename columns to snake case and drop the redundant `promo_code_used` column.
4. **Create features:** `age_group` and `purchase_frequency_days`.
5. **Load the cleaned data** into PostgreSQL.
6. **Answer business questions in SQL** on revenue, discounts, ratings, shipping, subscriptions, customer segments and top products.
7. **Build the dashboard** in Power BI.
8. **Share the findings** in a report and a Gamma presentation.

## Dashboard
<img width="745" height="440" alt="Screenshot 2026-12-30 114325" src="https://github.com/user-attachments/assets/96b468a8-b260-45b8-a7da-777597604691" />

The interactive Power BI dashboard shows:

- Number of customers, average purchase amount and average review rating
- Customer split by subscription status
- Revenue and sales by category and age group
- Filters for subscription status, gender, category and shipping type

## Results

- **Revenue:** $233,081 in total. Male customers contributed $157,890 and female customers $75,191.
- **Age groups:** Young Adults generated the most revenue ($62,143).
- **Subscriptions:** only 27% of customers subscribe. Their average spend ($59.49) is similar to that of non-subscribers ($59.87).
- **Loyalty:** 3,116 customers are classed as Loyal, 701 as Returning and 83 as New.
- **Discounts:** Hats had the highest share of discounted purchases (50%).
- **Ratings:** Gloves had the highest average rating (3.86).

### Recommendations

- Test stronger subscriber benefits.
- Reward repeat buyers to encourage loyalty.
- Review discounts to protect profit margins.
- Feature top-rated and best-selling products in campaigns.
- Target marketing at high-revenue age groups.

## How to Run

**Requirements:** Python 3, PostgreSQL and Power BI Desktop.

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```
2. Install the Python libraries:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. Create a PostgreSQL database and update the connection details in the notebook.
4. Run `jupyter notebook`, open the analysis notebook and run all cells.
5. Run the SQL script in your database.
6. Open the `.pbix` file in Power BI Desktop and refresh the data.

## Author

**Oluwadamilola Aluko**
