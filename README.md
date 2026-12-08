# 💳 Finance Analytics Dashboard (Power BI)

An interactive **Power BI** dashboard that gives a financial organization one place to monitor transaction performance, customer behavior, fees and taxes across customer segments, states and transaction types.

### **Link to Live Interactive DashBoard**: [Power BI DashBoard](https://app.powerbi.com/view?r=eyJrIjoiYjRiMTNmZWEtMWM5OS00ZWQzLTlkYTYtZWE0NTI2NzEwYmM0IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

## 📌 Business Problem

Management needed to track, in one place:

- Overall transaction growth and financial performance
- Monthly trends in transaction amounts
- Successful vs. failed vs. pending transactions
- Customer segment contribution
- State-wise performance
- Transaction-type profitability (amount, fees, tax)
- Gender-based customer analysis
- Year-over-Year (YoY) changes

## 🎯 Objectives

- Monitor core KPIs with YoY comparison
- Identify high-performing customer segments and states
- Analyze transaction patterns and trends
- Track operational fees and taxes
- Understand customer demographics
- Support better financial decisions and strategy

## 🗂️ Dataset

| Table | Rows | Description |
|---|---|---|
| `finance_transactions` | 50,000 | One row per transaction: id, date, account, customer, type, channel, merchant category, amount, fee, tax, currency, status, fraud flag, risk score, reference no. |
| `customers` | 5,000 | Customer profile: gender, date of birth, city, state, occupation, segment, annual income, join date, name |

- **Period covered:** 1 Jan 2023 – 30 Apr 2026
- **Source files:** CSV (`finance_transactions.csv`, `customers.csv`), loaded through Power Query

## 🧱 Data Model

Star-style model with these tables:

- **`finance_transactions`** (fact) → many-to-one → **`customers`** (dimension) on `customer_id`
- **`Date Table`**: `CALENDAR(MIN(transaction_date), MAX(transaction_date))` with Year, Month and Month No
- **`Calculations`**: a dedicated measure table
- **`Dynamic Metrics`**: a disconnected table that drives the metric switcher

## 🧮 DAX Highlights

All KPIs follow one pattern: a base measure, a prior-year measure, a difference and a YoY %.

```DAX
Total Amount       = SUM(finance_transactions[amount])
Total Transactions = DISTINCTCOUNT(finance_transactions[transaction_id])
Avg Transaction    = AVERAGE(finance_transactions[amount])
Total Fees         = SUM(finance_transactions[fee_amount])
Total Tax          = SUM(finance_transactions[tax_amount])

PY Amount          = CALCULATE([Total Amount], SAMEPERIODLASTYEAR('Date Table'[Date]))
YoY Amount         = [Total Amount] - [PY Amount]
YoY% Amount        = DIVIDE([YoY Amount], [PY Amount], 0)
```

The same PY / YoY / YoY% set exists for Transactions, Average Transaction, Fees and Tax.

**Dynamic Metric switcher:** a calculated table (`Total Amount`, `Total Fees`, `Total Tax`, `Total Transactions`) lets users switch the metric shown in the charts. `SELECTEDVALUE()` measures keep the dashboard titles in step with the selection.

## 📊 Dashboard Pages

### Page 1: Overview Analysis

- **KPI cards:** Total Amount, Total Transactions, Avg Transaction Value, Total Fees, Total Tax (with YoY)
- **Total Amount by Month:** area chart for trends and seasonality
- **Transaction Status:** donut (Success / Failed / Pending)
- **Customer Segment:** horizontal bar (Retail, Premium, SME, Corporate, Wealth)
- **State:** horizontal bar of top-performing regions
- **Transaction Type Analysis:** matrix with Amount, Fees, Tax and Count across 10 transaction types
- **Gender:** donut (Male / Female)

### Page 2: Transactions (detail grid)

A drill-down table of the underlying records: transaction ID, date, type, status, customer name, segment, gender, state, amount, fees, tax and average value.

### Filters (on both pages)

`Year` · `Dynamic Metric` · `Occupation` · `Category` (merchant category) · page navigator

## 🔎 Key Numbers (full period)

| Metric | Value |
|---|---|
| Total transaction amount | ~455.5M |
| Total transactions | 50,000 |
| Average transaction value | ~9,111 |
| Total fees | ~726K |
| Total tax | ~131K |
| Success / Failed / Pending (by count) | 42,869 / 5,096 / 2,035 |

**Observations from the data:**

- Annual totals are stable across 2023–2025 (~136–138M each); 2026 covers January to April only.
- **Retail** contributes the largest share of amount (~248M), followed by Premium (~84M) and SME (~72M).
- **Maharashtra**, **Karnataka** and **Gujarat** are the top three states by amount.
- **Loan EMI** and **Transfer** are the largest transaction types by amount.
- Failed and Pending transactions together account for roughly 14% of transactions by count.

## 🛠️ Tools & Skills

Power BI Desktop · Power Query · DAX (time intelligence, dynamic measures, measure tables) · Data modeling · Dashboard design and UX (page navigation, slicers, drill-through grid)
