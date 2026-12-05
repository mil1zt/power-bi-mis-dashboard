# Testing checklist: MIS Dashboard (.pbip)

Every number below was computed independently from the CSVs in `data/` and tied to the Excel pack (`Milind_P4_MIS_Cash_Forecast.xlsx`: MIS_BvA, KPI_Scorecard, Cash_Forecast_13W). If a visual shows something different, the dashboard is wrong, not the checklist.

## 1. Open the project

1. Copy the whole `power-bi-mis-dashboard` folder to `C:\PowerBI\` so the data sits at `C:\PowerBI\power-bi-mis-dashboard\data`. That path is the default, so nothing needs editing.  
   Somewhere else? After opening: **Home → Transform data → Edit parameters → DataFolder** and paste the full path of the `data` folder.
2. Double-click `MIS_Dashboard.pbip` (needs a 2026 build of Power BI Desktop; on an older build turn on *File → Options → Preview features → Power BI Project (.pbip) save option* and *Store reports using enhanced metadata format (PBIR)*, then restart).
3. The visuals are empty until data loads: **Home → Refresh**.
4. Work through the checks below. Tick each one.
5. When everything passes: **File → Save as → .pbix** if you want a single file to share.

**If something breaks**, send me: the page name, a screenshot, and the exact error text (click *See details* on the visual, or copy the message from the refresh dialog).

## 2. Data load

- [ ] Refresh finishes with no errors
- [ ] Model view shows 5 relationships: Fact_Actual and Fact_Budget → Dim_Account (AccountCode) and → Dim_Date (MonthStart); Fact_CashFlow → Dim_Week (WeekNo)
- [ ] Row counts (Table view, bottom-left): Dim_Account 25, Dim_Date 6, Fact_Actual 124, Fact_Budget 63, Fact_AR_Open 29, Fact_AP_Open 24, Dim_Week 13, Fact_CashFlow 59, Assumptions 12

## 3. Overview page (filter: Quarter = Q3 FY27)

| Card | Expected |
|---|---|
| Revenue | 24,061,300 |
| Gross margin | 33.6% |
| EBITDA | 4,690,128 |
| Profit before tax | 4,491,453 |
| PBT vs budget (fav +) | 136,053 |
| Revenue vs prior quarter | 7.2% (Q2 revenue 22,439,400) |

Revenue chart (actual / budget):

- [ ] Oct-26: 9,700,400 / 7,800,000
- [ ] Nov-26: 7,116,000 / 7,800,000
- [ ] Dec-26: 7,244,900 / 7,800,000

Variance bar chart (favourable +; bars must add up to the PBT variance of 136,053):

- [ ] Revenue: 661,300
- [ ] Other income: 87,671
- [ ] Cost of goods sold: -328,500
- [ ] Employee costs: 60,000
- [ ] Rent: 0
- [ ] Freight: -270,180
- [ ] Sales commission: 0
- [ ] Other operating expenses: -78,663
- [ ] Depreciation: 553
- [ ] Finance costs: 3,872

- [ ] Switch the Filters-pane quarter to Q2 FY27: actuals change, budget-based cards go blank (no Q2 budget). Switch back to Q3.

## 4. P&L Variance page

Matrix spot check, Freight, Dec-26: Actual 281,410, Budget 140,000, Variance -141,410 (orange font), Var % -101.0%.

- [ ] MIS lines run in P&L order (Revenue first, Tax last)
- [ ] Negative variances orange, positive green

Profit summary table:

| Month | Revenue | Gross profit | GM % | EBITDA | PBT | PBT budget | PBT vs budget | PAT |
|---|---|---|---|---|---|---|---|---|
| Oct-26 | 9,700,400 | 3,254,578 | 33.6% | 2,203,986 | 2,136,658 | 1,451,800 | 684,858 | 1,681,650 |
| Nov-26 | 7,116,000 | 2,387,487 | 33.6% | 1,256,204 | 1,190,941 | 1,451,800 | -260,859 | 855,281 |
| Dec-26 | 7,244,900 | 2,430,735 | 33.6% | 1,229,938 | 1,163,854 | 1,451,800 | -287,946 | 824,023 |
| **Total** | 24,061,300 | | 33.6% | 4,690,128 | 4,491,453 | 4,355,400 | 136,053 | |

## 5. Working Capital page

| Card | Expected |
|---|---|
| DSO (days) | 45.5 |
| DPO (days) | 39.5 |
| Inventory days | 27.0 |
| Cash conversion cycle | 33.0 |
| Current ratio | 2.66 |
| Open receivables | 14,029,758 |
| Check: AR vs trial balance | 0 |
| Check: AP vs trial balance | 0 |

Ageing (by invoice date, at 31 Dec 2026): 0-30 days 8,003,180, 31-60 days 6,026,578.

Customer exposure (sorted by open AR):

| Customer | Open AR | Overdue AR | Oldest invoice (days) |
|---|---|---|---|
| Warangal Agro Machinery | 2,308,110 | 575,085 | 56 |
| Medak Auto Components Pvt Ltd | 2,120,696 | (blank) | 58 |
| Nalgonda Precision Castings Pvt Ltd | 2,024,998 | (blank) | 28 |
| Godavari Engineering Works | 1,596,422 | 794,612 | 57 |
| Pune Hydraulics Pvt Ltd | 1,574,592 | (blank) | 45 |
| Chennai Conveyor Systems Pvt Ltd | 1,487,980 | (blank) | 48 |
| Kurnool Power Equipments | 1,141,768 | (blank) | 40 |
| Bidar Steel Structures | 1,119,230 | (blank) | 24 |
| Secunderabad Pump Works | 655,962 | (blank) | 19 |

## 6. 13-Week Cash page

| Card | Expected |
|---|---|
| Closing cash, week 13 | 11,172,991 |
| Lowest weekly closing balance | 7,183,107 |
| Week of lowest balance | W6 (08 Feb–14 Feb 2027) |
| Minimum cash buffer | 1,500,000 |

Weekly roll-forward table:

| Week | Opening | Receipts | Payments | Closing | Headroom |
|---|---|---|---|---|---|
| W1 | 8,198,577 | 3,478,003 | 3,444,904 | 8,231,676 | 6,731,676 |
| W2 | 8,231,676 | 1,754,424 | 1,536,086 | 8,450,014 | 6,950,014 |
| W3 | 8,450,014 | 2,133,086 | 2,213,448 | 8,369,652 | 6,869,652 |
| W4 | 8,369,652 | 1,855,490 | 987,606 | 9,237,536 | 7,737,536 |
| W5 | 9,237,536 | 997,100 | 2,610,050 | 7,624,586 | 6,124,586 |
| W6 | 7,624,586 | 1,093,521 | 1,535,000 | 7,183,107 | 5,683,107 |
| W7 | 7,183,107 | 3,355,520 | 1,845,000 | 8,693,627 | 7,193,627 |
| W8 | 8,693,627 | 3,147,490 | 1,658,833 | 10,182,284 | 8,682,284 |
| W9 | 10,182,284 | 2,100,000 | 2,241,500 | 10,040,784 | 8,540,784 |
| W10 | 10,040,784 | 2,515,124 | 1,535,000 | 11,020,908 | 9,520,908 |
| W11 | 11,020,908 | 2,100,000 | 2,955,000 | 10,165,908 | 8,665,908 |
| W12 | 10,165,908 | 2,100,000 | 1,535,000 | 10,730,908 | 9,230,908 |
| W13 | 10,730,908 | 2,100,000 | 1,657,917 | 11,172,991 | 9,672,991 |

- [ ] Combo chart: closing-balance line never drops below the buffer line; lowest point at W6

## 7. Cash Flow Detail page

- [ ] Matrix matches the Cash_Forecast_13W sheet line by line (Receipts section first, then Payments)
- [ ] Grand total net cash flow 2,974,414

## 8. Interactions

- [ ] Clicking a month bar on the Overview filters the cards and the variance chart (Revenue vs prior quarter goes blank for a single month, by design)
- [ ] Clicking a customer bar on Working Capital filters the customer table
- [ ] Every measure sits in a display folder in the `_Measures` table (P&L, Working capital, Cash, Assumptions)
