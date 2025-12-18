# Vendor Purchase, Sales & Inventory Analysis

## Overview
This project analyzes real-world vendor purchase, sales, and inventory data
using Python and pandas. The dataset contains multi-million rows of transactional
data and multiple related tables representing purchases, sales, pricing, and
inventory snapshots.

The goal of this analysis is to identify purchase trends, vendor-wise spending
patterns, and inventory risks to support data-driven procurement decisions.

---

## Dataset Description
The project uses multiple CSV files related to vendor operations:

- purchases.csv – Purchase transaction details
- sales.csv – Sales transaction records
- begin_inventory.csv – Inventory at the start of the period
- end_inventory.csv – Inventory at the end of the period
- purchase_prices.csv – Vendor pricing information
- vendor_invoice.csv – Vendor invoice and payment details

> Note: Raw CSV files are excluded from this repository due to file size limits.

---

## Objectives
- Analyze purchase trends over time
- Identify top vendors by total spend
- Detect vendor dependency and cost concentration
- Analyze inventory movement to identify stockout and overstock risks
- Optimize data handling for large-scale datasets

---

## Key Analysis Performed
- Data cleaning and schema validation
- Conversion of date fields from object to datetime
- Memory optimization using selective column loading and categorical encoding
- Vendor-wise spending analysis
- Inventory movement analysis (begin vs end inventory)
- Visualization of trends and risk patterns

---

## Key Insights
- Purchase spending shows clear time-based trends, indicating periodic
  procurement cycles.
- A small number of vendors account for a large share of total spending,
  highlighting potential vendor dependency risks.
- Inventory analysis reveals products with significant stock decreases,
  indicating potential stockout risks.
- Some products show increasing inventory levels, suggesting overstocking.

---

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- VS Code
- Git & GitHub

---

## Project Structure
vendor-data-analysis/
├── vendor_eda.ipynb
├── README.md
└── data/
└── vendor/

