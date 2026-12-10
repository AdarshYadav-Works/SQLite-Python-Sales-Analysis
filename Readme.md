# Retail Sales Analysis Using SQLite and Python

**Data Analyst Internship | Task 7 | Adarsh Yadav**

A foundational analysis of 20 synthetic electronics sales records using SQLite, SQL, Python, Pandas and Matplotlib in Google Colab. The aim is to summarize sales and compare product revenue with sales volume.

## Business Objectives

- Calculate transaction count, unique products, units sold and revenue.
- Compare product-level sales performance.
- Visualize revenue and sales volume and reconcile analytical totals.
- Translate findings into illustrative inventory and sales recommendations.

## Dataset and Methodology

The synthetic dataset covers five products from 1–10 November 2026. Prices are in INR. The SQLite table `sales` contains `sale_id`, `product`, `quantity`, `price` and `sale_date`.

The notebook creates the database, inserts records with parameterized SQL, executes analytical queries, loads the results into Pandas, plots two charts and performs nine validation checks.

## Key Results

| KPI | Result |
|---|---:|
| Sales Records | 20 |
| Unique Products | 5 |
| Total Units Sold | 136 |
| Total Revenue | INR 592,500 |

### Product Performance

| Product | Units Sold | Revenue (INR) |
|---|---:|---:|
| Laptop | 8 | 360,000 |
| Monitor | 10 | 120,000 |
| Headphones | 36 | 54,000 |
| Keyboard | 25 | 30,000 |
| Mouse | 57 | 28,500 |

## Visualizations

### Product Revenue

![Product-wise sales revenue](03_Visualizations/sales_chart.png)

### Product Sales Volume

![Product-wise sales volume](03_Visualizations/sales_volume_chart.png)

## Business Insights

- Laptop generates 60.76% of total revenue.
- Laptop and Monitor together generate 81.01% of total revenue.
- Mouse accounts for 41.91% of units sold but generates the lowest revenue.
- Revenue and sales volume represent different aspects of product performance.

## Strategic Recommendations

- Monitor the availability of high-revenue products.
- Evaluate revenue concentration risk.
- Monitor accessory inventory levels.
- Evaluate product bundling opportunities.
- Collect cost and inventory data before making profitability or replenishment decisions.

## Repository Structure

```text
SQLite-Python-Sales-Analysis/
├── 01_Data/
│   └── sales_data.db
├── 02_Notebook/
│   └── Sales_Analysis.ipynb
├── 03_Visualizations/
│   ├── sales_chart.png
│   └── sales_volume_chart.png
├── 04_Documentation/
│   └── Task7_Sales_Analysis_Report.docx
├── 05_Screenshots/
│   ├── 01_Database_Creation.png
│   ├── 02_Sales_Dataset.png
│   ├── 03_Overall_Sales_KPIs.png
│   ├── 04_Product_Wise_Analysis.png
│   ├── 05_Revenue_Visualization.png
│   ├── 06_Volume_Visualization.png
│   └── 07_Final_Validation.png
└── README.md
```

## How to Reproduce

1. Download Sales_Analysis.ipynb.
2. Open the notebook in Google Colab.
3. Select Runtime > Run all.
4. Verify the KPIs, charts and validation results.

No external dataset is required.

## Data Validation

Nine assertions passed, including four KPI checks, two aggregate reconciliations and three file-existence checks.

![Validation evidence](05_Screenshots/07_Final_Validation.png)

## Limitations

- Small synthetic dataset.
- Limited ten-day analysis period.
- No customer identifiers.
- No product cost or inventory information.
- Findings are illustrative and do not represent actual business impact.

## Tools and Technologies

- SQLite
- SQL
- Python
- Pandas
- Matplotlib
- Google Colab

## Skills Demonstrated

- Database creation
- SQL aggregation
- Exploratory data analysis
- KPI calculation
- Data visualization
- Data validation
- Business interpretation
- Strategic recommendations

## Conclusion

This project demonstrates a foundational end-to-end sales analysis workflow, transforming structured transaction records into meaningful business insights using SQL and Python.

## Author

**Adarsh Yadav**

Business Analyst and Data Analyst Aspirant
