# 📱 PhonePe Digital Payments — India Case Study

**Python-based data cleaning, exploratory data analysis, and business insight generation on PhonePe Pulse transaction data (2018–2021).**

This project analyzes state- and district-level digital payment trends across India using the official [PhonePe Pulse](https://www.phonepe.com/pulse/) dataset, uncovering patterns in transaction volume, user growth, device usage, and regional adoption of digital payments.

---

## 🔍 Overview

PhonePe Pulse publishes granular data on India's UPI-driven digital payments boom. This case study cleans and merges five raw datasets (state transactions, transaction splits, device data, district transactions, and district demographics), then explores them to answer real business questions such as:

- Which states drive the most transaction volume and value?
- How is app usage growing over time in a given state?
- What's the relationship between population density and transaction activity?
- Which phone brands dominate registered users in each state?
- How does average transaction value per user vary across India?

## 🛠️ Tools & Libraries

`Python` · `pandas` · `matplotlib` · `openpyxl` · `Jupyter Notebook`

## 🗂️ Project Structure

```
├── PhonePe Digital Payments Case Study.ipynb   # Full analysis notebook
├── visuals/                                    # Exported charts from the analysis
└── README.md
```

## 📊 Workflow

**1. Data Loading & Cleaning**
Loaded five sheets from the raw PhonePe Pulse Excel file, inspected structure/dtypes, and quantified missing values across each dataset.

**2. Exploratory Data Analysis**
Aggregated transactions and amounts by state, identified top/bottom performing states by average transaction value, and analyzed quarterly app-open trends.

**3. Data Merging & Validation**
Cross-checked district-level sums against state-level totals to catch discrepancies, then merged demographic, transaction, and device datasets on common keys (State/District).

**4. Correlation & Business Analysis**
Measured the correlation between population density and transaction volume, calculated average transaction value per registered user by state, and computed device-brand usage ratios.

**5. Visualization**
Built comparative bar charts, trend lines, a dual-axis time series, and a transaction-type pie chart to communicate findings.

## 📈 Key Insights

- **Maharashtra, Karnataka, and Telangana** consistently lead in both transaction count and total value.
- **Merchant payments and peer-to-peer transfers** dominate transaction type share nationally, with recharge & bill payments a distant third.
- District-level **population density shows a measurable positive relationship** with transaction volume, though with notable outliers (dense districts that underperform on digital payment adoption).
- **Average transaction value per registered user** varies significantly by state — highlighting differences in usage intensity, not just raw adoption.
- Device brand usage ratios reveal which manufacturers have the strongest footholds in each state's user base.

## 🖼️ Sample Visualizations

| | |
|---|---|
| ![Transaction Type Distribution](visuals/transaction_type_distribution_by_state.png) | ![Maharashtra Quarterly Transactions](visuals/maharashtra_quarterly_transactions_amount.png) |
| ![Density vs Transactions](visuals/density_vs_transactions_correlation.png) | ![Device Brand Usage](visuals/device_brand_usage_ratio_by_state_v2.png) |
| ![District Population](visuals/district_highest_population_per_state.png) | ![Transaction Type Pie](visuals/maharashtra_transaction_type_pie_2019q3.png) |

*(See the notebook for the full set of charts, including app-usage trend lines and district population breakdowns.)*

## 📁 Data Source

[PhonePe Pulse](https://github.com/PhonePe/pulse) — publicly available digital payments dataset covering Q1 2018 to Q2 2021.

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/python-data-analysis-case-study.git
cd python-data-analysis-case-study
pip install pandas matplotlib openpyxl jupyter
jupyter notebook "PhonePe Digital Payments Case Study.ipynb"
```

> Note: the raw PhonePe Pulse Excel file is not included in this repo due to size — download it from the [official PhonePe Pulse GitHub](https://github.com/PhonePe/pulse) and place it in the project folder before running.

---

*Author: Sudeshna Biswas*
