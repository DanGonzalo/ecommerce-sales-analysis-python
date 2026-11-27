# E-commerce Sales Analysis | Python

## Project Overview

This project explores real-world e-commerce transactions
using Python, Pandas and Matplotlib.

The objective is to identify sales trends, best-selling
products, geographic performance and data quality issues.

Dataset: UCI Machine Learning Repository - Online Retail

## Dataset

- 541,909 transaction records
- 8 original columns
- Period: December 2010 to December 2011
- Transactions from a UK-based online retailer

Source:
https://archive.ics.uci.edu/dataset/352/online+retail

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

## Analysis Performed

### 1. Data Quality

Explored missing values, zero prices, negative quantities
and cancelled invoices.

### 2. Monthly Sales Performance

Analyzed positive sales by month and identified
a significant increase during autumn 2011.

December 2011 was excluded from full-month comparisons.
![Monthly E-commerce Sales Performance](figures/monthly_sales.png)

### 3. Product Performance

Identified the top revenue-generating products.

Investigated an unusually large transaction and its
impact on product rankings.

### 4. Geographic Performance

Analyzed sales distribution across countries.

The United Kingdom was the dominant market, followed
by international markets including Ireland,
the Netherlands, Germany and France.

## Key Findings

- November 2011 recorded the highest positive monthly sales
  among the complete months analyzed.
- REGENCY CAKESTAND 3 TIER ranked first in the
  adjusted product analysis.
- A single large transaction significantly affected
  the initial product ranking.
- The business showed strong geographic concentration
  in the United Kingdom.

## Methodology & Limitations

Positive sales were calculated using transactions with
positive quantities and unit prices, excluding invoice
numbers beginning with C.

Results do not represent net revenue after returns.

Selected non-product descriptions were excluded
from product rankings.

Unusual transactions require further validation.

## How to Run

1. Download the Online Retail dataset from the UCI source.
2. Extract `Online Retail.xlsx` into the `data/` folder.
3. Install the required Python packages:
   `pip install pandas matplotlib openpyxl ipykernel`
4. Open `notebooks/ecommerce_analysis.ipynb` in VS Code.
5. Select a Python kernel and run all cells.

## Project Structure

- `data/` - Original dataset
- `notebooks/` - Python analysis notebook
- `README.md` - Project documentation

## Author

Daniel Gonzalo

Aspiring Business Data Analyst
Focused on E-commerce, Business Intelligence
and Data Analytics.
