# Retail Inventory Analysis

## Overview

This project analyzes a fictional retail inventory dataset to identify products that may need replenishment, estimate inventory value, and summarize sales demand. It demonstrates a practical Python data-analysis workflow using pandas and matplotlib.

The dataset is synthetic and is intended for learning and portfolio demonstration. It does not represent a real company.

## Project objectives

- Clean and validate inventory records.
- Identify products at or below their reorder level.
- Estimate inventory value using current stock and unit cost.
- Classify replenishment priority using stock levels and supplier lead time.
- Explore stock distribution by category and recent product demand.
- Generate reusable output files and automated tests.

## Technologies

- Python
- pandas
- matplotlib
- unittest

## Project structure

```text
retail_inventory_analysis/
├── data/
│   └── inventory.csv
├── src/
│   └── inventory_analysis.py
├── tests/
│   └── test_inventory_analysis.py
├── outputs/
├── requirements.txt
└── README.md
```

## Analysis workflow

1. Load the CSV dataset.
2. Standardize column names and text fields.
3. Convert numeric fields and remove incomplete or duplicate records.
4. Validate inventory quantities and product costs.
5. Calculate inventory value, average daily sales, and estimated days of stock.
6. Classify stock status and replenishment priority.
7. Calculate key performance indicators.
8. Export a cleaned dataset and visualizations.

## Key indicators

- Total products analyzed
- Products requiring replenishment
- Replenishment rate
- Total inventory value
- Average units in stock per product
- Number of high-priority replenishment items

## Generated outputs

Running the analysis creates the following files in `outputs/`:

- `cleaned_inventory.csv`
- `stock_by_category.png`
- `stock_status.png`
- `top_selling_products.png`

## How to run

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the analysis from the project root:

```bash
python src/inventory_analysis.py
```

Run the automated tests:

```bash
python -m unittest discover -s tests -v
```

## Notes

The reorder classification is based on whether current stock is less than or equal to the configured reorder level. High priority is assigned to reorder items with a supplier lead time of at least 10 days. These rules are illustrative and can be adjusted for a real business context.

## Possible improvements

- Add monthly historical inventory data.
- Forecast demand using time-series methods.
- Include supplier reliability and purchase-order information.
- Build an interactive dashboard.
- Compare reorder policies and estimate potential stockout risk. 
