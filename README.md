# MIS Dashboard in Power BI

A five-page management reporting dashboard for **Sahyadri Tooling & Supplies Pvt Ltd**, a fictional trading company (all data simulated). It covers budget vs actual, P&L variance with commentary, working capital and a 13-week cash forecast. It is saved as a Power BI Project (`.pbip`), so the data model, every DAX measure and every visual are plain text that can be reviewed on GitHub.

Every number on the dashboard ties to the Excel MIS pack from my [accounting portfolio](https://github.com/mil1zt/accounting-portfolio) (P4 MIS & Cash Forecast): Q3 revenue 24,061,300, PBT 4,491,453, DSO 45.5 days, closing cash in week 13 11,172,991.

![Overview page](images/overview.png)

## Pages

| Page | What it answers |
|---|---|
| Overview | How did the quarter go against budget? Revenue, gross margin, EBITDA, PBT, PBT vs budget, revenue growth on the prior quarter, plus a variance bridge by MIS line |
| P&L Variance | Which lines drove it, month by month? Matrix of actual, budget, variance and variance % with adverse items in orange, a profit summary and management commentary |
| Working Capital | How fast does cash come back? DSO, DPO, inventory days, cash conversion cycle, current ratio, receivables ageing by customer, and tie-out checks to the trial balance |
| 13-Week Cash | Will we stay above the ₹15 lakh minimum buffer? Weekly closing balance against the buffer, the lowest point and its week, and a weekly roll-forward |
| Cash Flow Detail | The full 13-week forecast by receipt and payment line |

## Screenshots

| P&L Variance | Working Capital |
|---|---|
| ![P&L variance](images/pnl-variance.png) | ![Working capital](images/working-capital.png) |
| **13-Week Cash** | **Cash Flow Detail** |
| ![13-week cash](images/cash-forecast.png) | ![Cash flow detail](images/cash-flow-detail.png) |

## Data model

Star schema loaded with Power Query from CSV files in `data/` (folder path set by the `DataFolder` parameter):

- `Fact_Actual`, `Fact_Budget` (month × account, ledger sign: debit +, credit −) → `Dim_Account` (MIS line, Schedule III line, sign) and `Dim_Date` (month, quarter)
- `Fact_CashFlow` (week × cash line) → `Dim_Week`
- `Fact_AR_Open`, `Fact_AP_Open`: open items at 31 Dec 2026. Power Query adds days outstanding, days overdue, age bucket and status
- `Assumptions`: balance sheet figures from the adjusted trial balance, GST gross-up rates, minimum cash buffer
- `_Measures`: 58 DAX measures in display folders (P&L, Working capital, Cash, Assumptions), each with a description

Measures worth reading (in `MIS_Dashboard.SemanticModel/definition/tables/_Measures.tmdl`):

- **Variance**: positive means favourable on every line, whether it's income or a cost, because it compares the ledger amounts as budget minus actual. It stays blank for months with no budget.
- **Revenue Prior Quarter**: uses a quarter index instead of time-intelligence functions, and returns blank unless one full quarter is selected, so a single month is never compared with a whole quarter.
- **Closing Balance / Lowest Balance Week**: a running total from the opening cash, then `ADDCOLUMNS` + `MINX` to find the week with the lowest projected balance.
- **DSO / DPO**: receivables and payables include GST, so revenue and purchases are grossed up before dividing. This is the same basis as the Excel KPI scorecard.
- **Check measures**: the AR and AP ledgers tie to the trial balance, and PBT built up line by line equals the ledger total. Each must show 0.

## Open it

1. Clone or download this repo into `C:\PowerBI\` (the default data path is `C:\PowerBI\power-bi-mis-dashboard\data`), or open the project and change **Transform data → Edit parameters → DataFolder**.
2. Open `MIS_Dashboard.pbip` in Power BI Desktop and click **Refresh**.

[TESTING.md](TESTING.md) lists the value every card, chart and table should show.

All companies and data are fictional (simulated).

## Related projects

- [Automated Bank Reconciliation Engine (Python)](https://github.com/mil1zt/bank-reconciliation-engine)
- [Finance Data Mart in SQL](https://github.com/mil1zt/finance-data-mart-sql)
- [Payments Settlement Reconciliation (Python + SQL)](https://github.com/mil1zt/payments-settlement-reconciliation)
- [Accounting portfolio: close, GST/TDS and audit working papers in Excel](https://github.com/mil1zt/accounting-portfolio)
