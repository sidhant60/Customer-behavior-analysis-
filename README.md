# Customer Shopping Behavior Analysis

End-to-end analysis of 3,900 retail purchases: Python for cleaning, PostgreSQL
for business queries, Power BI for the dashboard.

## Goal
Find spending patterns, customer segments, product preferences and discount
behaviour to support business decisions.

## Tools
Python (pandas, NumPy, SQLAlchemy) | PostgreSQL | Power BI | Jupyter Notebook

## Workflow
1. **Clean (Python):** checked structure with `info()` and `describe()`; filled
   37 missing review ratings with the median rating of each category; renamed
   columns to snake_case; created `age_group` and `purchase_frequency_days`;
   dropped `promo_code_used` because it duplicated `discount_applied`.
2. **Load:** saved the cleaned DataFrame into PostgreSQL.
3. **Analyse (SQL):** answered 10 business questions (below).
4. **Visualise (Power BI):** interactive dashboard with filters for
   subscription, gender, category and shipping type.

## Key findings
- Male customers brought about 68% of revenue ($157,890 vs $75,191).
- Subscribers are 27% of customers and spend about the same per order
  ($59.49 vs $59.87), so subscription does not mean higher spending.
- Express shipping orders average slightly more ($60.48) than Standard ($58.46).
- The most discount-reliant products are Hat (50.0%), Sneakers (49.7%),
  Coat (49.1%), Sweater (48.2%) and Pants (47.4%).
- Young Adults are the top revenue age group ($62,143), but all four age
  groups are fairly close.
- Top-rated products: Gloves (3.86), Sandals, Boots, Hat, Skirt.
- 3,116 of 3,900 customers fall into the "Loyal" segment.

## SQL questions answered
Revenue by gender, high-spending discount users, top-rated products, shipping
comparison, subscribers vs non-subscribers, discount-dependent products,
customer segmentation, top 3 products per category, repeat buyers and
subscriptions, revenue by age group.

## Recommendations
Promote subscriber benefits, add a loyalty programme, review the discount
policy, feature top-rated and best-selling products, and target high-revenue
age groups.

## Files
- `notebook.ipynb`: cleaning and loading
- `queries.sql`: all SQL queries
- `dashboard.png`: Power BI screenshot
