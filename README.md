# STOCK_MARKET_ANALYSIS_USING_SQL_SERVER

## 📌 Project Overview

Analyzed stock market price data for five companies (AAPL, AMZN, JPM, MSFT, XOM) using **Microsoft SQL Server (T-SQL)** from a Jupyter Notebook. Practiced SQL from basic queries to advanced analytics: filtering, aggregation, `CASE`, subqueries, CTEs, window functions, and `PIVOT` / `UNPIVOT`, through 30 questions in 5 phases.

**Author:** Sudarshan

## 📁 Project Structure

```text
RETAIL_SALES_ANALYSIS_USING_PYTHON/
│
├── dataset/
│   └── sales_dataset.csv
│
├── notebooks/
│   └── sales_data_analysis.ipynb
│
├── README.md
└── .gitignore
```

## 🛠️ Technologies Used

- Microsoft SQL Server (T-SQL)
- Python
- Jupyter Notebook
- `ipython-sql` (`%sql` / `%%sql` magic)
- `pymssql` and SQLAlchemy

## 🎯 Project Objectives

- Create a SQL Server table and load stock price data.
- Retrieve and filter stock records with `SELECT`, `WHERE`, `BETWEEN`, `TOP`.
- Summarize data with `GROUP BY`, `HAVING`, and aggregate functions.
- Categorize and calculate values with `CASE WHEN` and expressions.
- Solve problems with subqueries and CTEs.
- Analyze time series data with window functions.
- Reshape data with `PIVOT` and `UNPIVOT`.

## 🗄️ Database and Table

- **Database:** `Data_Analysis`
- **Table:** `stocks_prices`

```sql
CREATE TABLE stocks_prices (
    stock_id    INT IDENTITY(1,1) PRIMARY KEY,
    symbol      VARCHAR(10) NOT NULL,
    trade_date  DATE NOT NULL,
    open_price  DECIMAL(12,4),
    high_price  DECIMAL(12,4),
    low_price   DECIMAL(12,4),
    close_price DECIMAL(12,4) NOT NULL,
    volume      BIGINT NOT NULL
);
```

| Column | Description |
|---|---|
| `stock_id` | Auto-generated primary key |
| `symbol` | Stock ticker (AAPL, AMZN, JPM, MSFT, XOM) |
| `trade_date` | Trading date (January 2014) |
| `open_price` | Opening price |
| `high_price` | Highest price of the day |
| `low_price` | Lowest price of the day |
| `close_price` | Closing price |
| `volume` | Number of shares traded |

## 🔍 Topics Covered (30 Questions)

| Phase | Questions | Topics |
|---|---|---|
| 1. Basic Queries | Q1 - Q8 | `SELECT`, `DISTINCT`, `WHERE`, `BETWEEN`, `TOP` |
| 2. Aggregation | Q9 - Q16 | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, `DATENAME` |
| 3. Intermediate Analysis | Q17 - Q22 | `CASE WHEN`, calculated columns, subqueries, CTE, correlated subquery |
| 4. Advanced SQL Analytics | Q23 - Q28 | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `LAG`, `LEAD`, running total |
| 5. PIVOT and UNPIVOT | Q29 - Q30 | Rows to columns and back |

## 💡 Key Findings

| Symbol | Average Close | Highest Close | Lowest Close |
|---|---|---|---|
| AMZN | 396.67 | 407.05 | 384.20 |
| XOM | 98.17 | 101.07 | 93.99 |
| AAPL | 77.04 | 79.62 | 71.40 |
| JPM | 57.60 | 59.49 | 55.09 |
| MSFT | 36.28 | 37.16 | 34.98 |

- **AMZN** has the highest average closing price and is the only stock averaging above 100.
- **AMZN** also has the highest closing price in the data: 407.05 on 21 Jan 2014.
- **MSFT** has the lowest average closing price.
- Using `NTILE(4)`, AMZN and XOM fall in the top quartile and MSFT in the bottom quartile.

## ▶️ How to Run

**1. Install the requirements**
```bash
pip install jupyter ipython-sql sqlalchemy pymssql
```

**2. Start SQL Server** and create a database named `Data_Analysis`.

**3. Open the notebook**
```bash
jupyter notebook
```

**4. Connect to your database** in the notebook:
```python
%load_ext sql
%sql mssql+pymssql://<username>:<password>@localhost:1433/Data_Analysis
```

**5. Run the cells from top to bottom.** The notebook creates the `stocks_prices` table, inserts the data, and then runs the 30 queries.

> 🔒 **Security:** never commit your real username or password to GitHub. Keep credentials in an environment variable or a local config file, and keep that file out of the repository.

## ⚠️ Notes

- The data covers only **January 2014** (about 20 trading days per stock).
- The `INSERT` cell adds 100 rows. If it is run twice, every row is duplicated (200 rows), which doubles counts and volume totals. Run the `DROP TABLE` / `CREATE TABLE` cell first to reset.
- Use `PARTITION BY symbol` with `LAG`, `LEAD`, and running totals so one stock is not compared with another.
- `PIVOT` needs an aggregate function, and `UNPIVOT` skips `NULL` values.

## 🚀 Future Improvements

- Load the full dataset from CSV using `BULK INSERT`.
- Add moving averages and daily returns.
- Build a dashboard in Power BI.
- Add charts of the SQL results using Matplotlib.
