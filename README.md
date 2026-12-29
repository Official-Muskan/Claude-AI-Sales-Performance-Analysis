# Claude-AI-Sales-Performance-Analysis
AI-assisted Power BI project built with Claude, featuring a star schema model, date table, 41 DAX measures and an interactive sales dashboard (2024–2025)
Built with the help of Claude (AI by Anthropic). Prompts were written by me; Claude created the data model, DAX measures, dashboard and documentation
##  Sales Performance Analysis

A Power BI project analysing sales, profitability and expenses for 2024 and 2025.

## Data
- Source table: `Profit_Loss_Data` (6,000 rows, 3,000 per year).
- `Table1` holds duplicate data. It is not linked to the model.

## Data model
Star schema with `Profit_Loss_Data` as the fact table. All relationships are many-to-one, single direction.

| Table | Key | Contents |
|---|---|---|
| `Date_Table` | Date | 1 Jan 2024 to 31 Dec 2025, marked as date table |
| `Dim_Product` | Product | 30 products and categories |
| `Dim_Geography` | State | 20 states and regions |
| `Dim_Salesperson` | Salesperson | 10 salespeople |
| `Dim_Channel` | Sales_Channel | 4 channels |

## Measures (41)
1. Sales (9)
2. Profitability (9)
3. Expenses (10)
4. Time Intelligence (10)
5. Ranking and Share (3)

## Headline results
| KPI | 2024 | 2025 |
|---|---|---|
| Revenue | 71,197,493 | 68,860,792 |
| Gross margin | 36.5% | 37.0% |
| Operating profit | 12,904,633 | 12,826,041 |
| Operating margin | 18.1% | 18.6% |

## Dashboard
A separate interactive web page with Year, Region, Channel and Category slicers, KPI cards, charts and a category table. It is a static snapshot with rounded figures, not a Power BI report page. The monthly trend responds only to Year and Region.

## Known data issues
- Revenue differs by more than 1 from units x price x (1 - discount) on 5,813 rows.
- Some `Profit_Margin_%` values do not match operating profit / revenue.
- Many customer IDs have more than one `Customer_Type`.

## Future scope
- Resolve the data issues above and add automated data quality checks.
- Build the report pages in Power BI Desktop, with drill-through by product, state and salesperson.
- Add target or budget data for achievement and variance KPIs.
- Publish to Power BI Service with scheduled refresh.
- Add row-level security by region.
- Add a customer dimension for retention and segment analysis.
- Add revenue and profit forecasting.
- Set alerts for falling revenue or margin.
- Remove `Table1` and turn off Auto date/time once confirmed unused.
