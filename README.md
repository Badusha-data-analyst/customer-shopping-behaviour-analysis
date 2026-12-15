# Customer Shopping Behaviour Analysis (Python, NumPy, Pandas)

An end-to-end exploratory data analysis of 4,310 raw retail orders (4,200 after cleaning) to uncover what sells, who buys, how they pay, where activity is highest, and how satisfied customers are.

![Dashboard](customer_shopping_dashboard.png)

## Business Objective
Identify purchasing patterns across product categories, customer age groups, gender, regions, payment methods, returns, and satisfaction so a retailer can make data-driven decisions on inventory, marketing, and payments.

## Dataset
| Item | Detail |
| :--- | :--- |
| File | `retail_sales_dataset.csv` (raw) and `shopping_trends_cleaned.csv` (cleaned output) |
| Raw size | 4,310 rows x 21 columns (4,280 rows with data, 30 fully blank rows) |
| Cleaned size | 4,200 rows x 21 columns |
| Granularity | One row per order |
| Product categories | 7 (Clothing, Groceries, Sports, Electronics, Beauty, Furniture, Books) |
| Products | 42 |
| Cities / Regions | 20 cities across 5 regions (North, South, East, West, Central) |
| Payment methods | 6 (UPI, Credit Card, Cash on Delivery, Debit Card, EMI, Net Banking) |
| Order statuses | 9 |

**Columns:** order_id, order_date, customer_id, customer_name, age, gender, region, city, product_category, product_name, quantity, unit_price, discount_pct, sales_amount, profit, shipping_cost, payment_method, customer_satisfaction, return_flag, order_status, days_to_ship

### Data Quality Issues Found (raw data)
- **Blank rows:** 30 rows (0.70%) are empty across all core columns
- **Duplicates:** 109 duplicate rows flagged by pandas, of which 80 are true duplicate orders (the rest are the blank rows)
- **Missing values:** customer_satisfaction 378 (8.77%), discount_pct 167 (3.87%), age 160 (3.71%), quantity 140 (3.25%), days_to_ship 130 (3.02%)
- **Invalid ages:** 346 records outside 18-100 (range was -7 to 999)
- **Gender inconsistencies:** 11 spelling variants standardised to Female / Male / Other
- **Other anomalies:** negative shipping cost (min -4.29), days_to_ship from -1 to 100, extreme sales outlier (max 17.36M)

### Cleaning Applied
1. Removed 30 fully blank rows
2. Removed 80 duplicate orders (4,310 rows -> 4,200 rows)
3. Set invalid ages (under 18 or over 100) to missing
4. Set negative shipping costs and invalid delivery days (negative or over 30) to missing
5. Standardised column names, data types, and gender values

## Tools
Python | Pandas | NumPy | Matplotlib | Seaborn | Google Colab

## Methodology
1. Loaded and profiled the data (shape, dtypes, summary stats)
2. Data quality assessment (missing values, duplicates, range validation)
3. Cleaning: removed blank rows and duplicates, handled invalid values, standardised types and gender values
4. EDA answering 8 business questions
5. NumPy statistics (mean, median, std, percentiles)
6. Visualisation dashboard (5 charts), pivot table, and merge analysis

## Key Insights
All figures below are from the cleaned dataset (4,200 orders).

**Sales and categories**
- Electronics generated the highest sales: about 155.64M (roughly 59% of total sales of 264.27M)
- Electronics + Furniture together make up about 80% of revenue
- Clothing has the most transactions (632) but only 11.56M in sales (about 4% of revenue)
- Groceries is the weakest in value: 1.01M (under 0.5% of sales) despite 607 transactions

| Category | Transactions | Total Sales | Avg Satisfaction |
| :--- | ---: | ---: | ---: |
| Electronics | 608 | 155.64M | 3.00 |
| Furniture | 576 | 56.71M | 3.03 |
| Sports | 614 | 31.69M | 2.91 |
| Clothing | 632 | 11.56M | 3.06 |
| Beauty | 601 | 3.88M | 3.04 |
| Books | 562 | 3.78M | 3.11 |
| Groceries | 607 | 1.01M | 2.98 |

**Purchase value**
- Mean order value: 62,921.38 vs median: 9,647.90. A small number of very large orders pull the average up, so the median is the better "typical" figure
- Std deviation 319,474.54; 25th percentile 2,472.30; 75th percentile 50,524.85

**Customers**
- Highest average spend by age: 36-45 (63,498), followed by 18-25 (61,597); 65+ spends the least (30,528)
- By gender: Male has the highest average order (66,041) vs Female (62,502) and Other (60,232). "Other" also includes any gender values that could not be matched to Male or Female
- Electronics is the top category for every gender; Females spend the most per Electronics order (315,522); Males spend about 2x Females on Clothing (22,685 vs 10,253) and Sports (77,814 vs 37,372)

**Regions and payments**
- West leads in order count (869), followed closely by South (866), then North (848), East (833), and Central (784)
- UPI is the most used payment method (749), then Credit Card (721) and Cash on Delivery (703); Net Banking is lowest (661)

**Seasonality**
- Sales peak in January (32.59M), with strong April (27.23M) and July-August (about 26M)
- Lowest months are October-December (about 13-14M)

**Returns and satisfaction**
- 612 orders (14.6%) were returned, worth 35.52M in sales
- Average satisfaction is about 3.0 out of 5; Books rate highest (3.11) and Sports lowest (2.91)

## Recommendations
1. **Prioritise Electronics and Furniture:** increase inventory and marketing spend on the two categories driving about 80% of revenue
2. **Target the 36-45 and 18-25 segments** with premium and bundle campaigns; create value offers to grow the low-spending 65+ group
3. **Grow Groceries and Clothing basket value:** high order counts but low revenue, so use bundles, minimum-order offers, and cross-selling
4. **Push UPI** with cashback and rewards, and reduce Cash on Delivery to lower returns and handling cost
5. **Plan around seasonality:** stock up and run campaigns ahead of January, April, and July-August; use targeted promotions to lift October-December
6. **Reduce returns and fix Sports satisfaction:** investigate return reasons (14.6% return rate) and quality issues in the lowest-rated Sports category
7. **Protect West and South** as the top regions, and run growth campaigns in Central, the lowest-activity region

## Limitations
- Extreme high-value orders were kept in the data, so mean values are skewed; the median is the more reliable measure of a typical order
- Months are aggregated across all years, so seasonality is an average pattern, not a single-year trend
- Delivery days above 30 were treated as invalid; this threshold is an assumption
- Currency is not specified in the dataset; amounts are shown as raw values

## How to Run
```bash
git clone https://github.com/Badusha-data-analyst/customer-shopping-behaviour-analysis.git
cd customer-shopping-behaviour-analysis
pip install -r requirements.txt
jupyter notebook customer_shopping_analysis.ipynb
```
The notebook was built in Google Colab. If running locally, change `/content/retail_sales_dataset.csv` in the load cell to `retail_sales_dataset.csv`.

## Author
**Badusha** | Aspiring Data Analyst
GitHub: [Badusha-data-analyst](https://github.com/Badusha-data-analyst)
