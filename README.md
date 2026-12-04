# Bluestock Mutual Fund Analytics

A data analytics project focused on analyzing mutual fund performance, investor transactions, NAV trends, and risk metrics using Python, SQL, and data visualization.

## Project Overview

This project analyzes mutual fund data to identify performance trends, evaluate investment risk, compare funds against market benchmarks, and generate data-driven insights.

The analysis covers 40 mutual fund schemes, historical NAV data, investor transactions, and fund performance metrics.

## Objectives

- Analyze historical mutual fund NAV data.
- Evaluate fund returns and risk.
- Compare mutual funds against market benchmarks.
- Analyze investor transaction patterns.
- Build a data-driven fund performance scorecard.
- Generate visual reports to support investment analysis.

## Technology Stack

- **Programming:** Python
- **Libraries:** Pandas, NumPy, SciPy, Matplotlib, Seaborn
- **Database:** SQLite
- **Development:** VS Code, Jupyter Notebook
- **Version Control:** Git and GitHub

## Project Structure

```text
Bluestock_Mutual_Fund_Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── reports/
│
├── EDA_Analysis.ipynb
├── Performance_Analytics.ipynb
├── bluestock_mf.db
└── README.md
```

## Key Analysis Modules

### 1. Exploratory Data Analysis
- Dataset inspection and data quality checks.
- Fund category and fund house analysis.
- Direct vs regular plan comparison.
- Investor demographics and transaction analysis.
- NAV anomaly investigation.

### 2. Performance Analytics
- CAGR (1-year, 3-year, and 5-year where data permits).
- Sharpe Ratio.
- Sortino Ratio.
- Alpha and Beta.
- Maximum Drawdown.
- Benchmark comparison.
- Tracking Error.

### 3. Fund Performance Scorecard

Developed a weighted scoring model to rank 40 mutual fund schemes.

| Metric | Weight |
|---|---:|
| 3-Year CAGR | 30% |
| Sharpe Ratio | 25% |
| Annualized Alpha | 20% |
| Expense Ratio | 15% |
| Maximum Drawdown | 10% |

The final score is calculated on a 100-point scale using percentile-based rankings.

## Key Findings

- Analyzed 40 mutual fund schemes.
- Processed 46,000 NAV records.
- Calculated risk and return metrics for fund comparison.
- Identified the top-performing schemes using a weighted scorecard.
- Evaluated five shortlisted funds against their assigned benchmarks.

## Important Methodology Notes

- The available NAV history covers approximately 4.4 years, so 5-year CAGR is unavailable for the full analysis period.
- The risk-free rate used for Sharpe and Sortino calculations is 6.5%.
- Annualized daily-return calculations use 252 trading days.
- The scorecard compares schemes across categories, so rankings should not be treated as strictly like-for-like investment recommendations.
- Benchmark alignment and data quality should be considered when interpreting alpha, beta, and benchmark comparison results.
- Tracking error measures deviation from benchmark returns; lower tracking error does not automatically indicate better performance for an actively managed fund.

## Reports

Generated analytical outputs are available in the `reports/` directory, including:

- Fund performance scorecard.
- Alpha and Beta analysis.
- Tracking Error report.
- Top-five fund benchmark comparison chart.

## Disclaimer

This project is developed for educational and analytical purposes. The findings are based on the available dataset and should not be considered financial or investment advice.

## Author

**Meenu G S**

Information Science and Engineering Student

GitHub: [Meenugs1](https://github.com/Meenugs1)

Project Repository: [Bluestock Mutual Fund Analytics](https://github.com/Meenugs1/Bluestock_Mutual_Fund_Analytics)

## Project Structure

```text
Bluestock_Mutual_Fund_Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── reports/
│
├── EDA_Analysis.ipynb
├── Performance_Analytics.ipynb
│
├── create_database.py
├── data_ingestion.py
├── load_database.py
├── populate_date_dimension.py
├── verify_database.py
│
├── fund_master_analysis.py
├── investor_transactions_analysis.py
├── investor_transactions_cleaning.py
├── nav_history_cleaning.py
├── live_nav_fetch.py
├── scheme_performance_cleaning.py
│
├── schema.sql
├── queries.sql
│
├── data_dictionary.md
├── data_quality_report.md
├── investor_transactions_report.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: The SQLite database file is generated locally and is not listed as a source file in this structure.*