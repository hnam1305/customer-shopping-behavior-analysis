# Customer Shopping Behavior Analysis

An analysis of 3,900 customer shopping records using Python, PostgreSQL and Power BI.

![Dashboard](Images/dashboard.png)

## Business questions
- Do subscribers spend more per purchase than non-subscribers?
- Are repeat buyers more likely to subscribe?
- How do purchase totals differ by gender, category and age group?
- Which products are most often bought with a discount?

## Workflow
1. **Python (pandas):** checked data quality, renamed columns, created `age_group` and `purchase_frequency_days`, removed a redundant column.
2. **PostgreSQL:** answered 10 business questions with SQL.
3. **Power BI:** built an interactive dashboard with KPI cards, charts and slicers.

## Key findings
- Subscribers are 27% of records, and their average purchase ($59.49) is close to that of non-subscribers ($59.87).
- Customers with more than 5 previous purchases subscribe at 27.6%, compared with 22.4% for the rest.
- Male customers account for 68% of records and about $158k of $233k in purchases.
- Hats have the highest share of discounted purchases (50%).

## Limitations
- No order date or order ID, so there is no time trend or verified order count.
- All subscribers in this dataset are male and used a discount, so the effects of subscription, gender and discount cannot be separated.
- The results are descriptive and do not prove causes.

## Repository structure
```
Excel/        shopping_trends.csv
Python/   analysis.ipynb
SQL/         customer_queries.sql
PowerBI/   customer_trend_dashboard.pbix
Report/      Customer_Shopping_Behavior_Analysis.pdf
Images/      dashboard.png
```

## How to run
1. `pip install -r requirements.txt`
2. Create a PostgreSQL database named `customer_trends`.
3. Run `notebooks/analysis.ipynb` (it asks for your PostgreSQL password).
4. Run the queries in `sql/customer_queries.sql`.
5. Open the `.pbix` file in Power BI Desktop.

## Data source
Kaggle: https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset/data

## Author
Nguyen Hai Nam, IT student at the University of Greenwich (Hanoi Campus)
