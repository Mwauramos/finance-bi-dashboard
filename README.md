# Finance Business Intelligence Dashboard

A three page Power BI report comparing six large US companies (Amazon, Apple, Coca-Cola, Microsoft, PepsiCo and Walmart) on financial performance, financial position, profitability and leverage, built from SEC filings.

## Business question
How do these companies compare on size, profitability and balance sheet strength, and which ones combine high margins with low leverage?

## Data source
SEC Financial Statement Data Sets (sub, num, pre and tag files) for the quarters 2025q4, 2026q1 and 2026q3, downloaded from the SEC website. The three quarters are combined, then filtered to annual filings (form 10-K) for six companies, identified by CIK: Amazon, Apple, Coca-Cola, Microsoft, PepsiCo and Walmart. Fiscal years in the data span 2025 to 2026, and fiscal year ends differ between companies, so figures are not aligned to a single calendar year.

The raw files are not stored in this repository because of their size. Download them from the SEC Financial Statement Data Sets page and place them in data/raw.

## What I did

Power Query
* Combined the quarterly sub tables (SUB_2025q4, SUB_2026q1, SUB_2026q3) into SUB_10K, filtered to form 10-K and the six target CIKs.
* Combined the quarterly num tables (NUM_2025q4, NUM_2026q1, NUM_2026q3) into NUM_all using Table.Combine.
* Built a company reference table (name, ticker, CIK, industry) and fixed its headers.
* Matched filings to companies on CIK, handling the CIK data type so the join succeeded.
* Mapped formal company names to short display names.

Data model
* Merge1 combines filing values with the company reference table through the CIK key.

DAX
* Base measures: Revenue, Net Income, Operating Cash Flow, Total Assets and Total Liabilities.
* Ratios: Net Profit Margin (net income divided by revenue) and Debt to Assets (total liabilities divided by total assets).
* Combined totals: Revenue Total, Net Profit Margin Total and Debt to Assets Total use SUMX over companies so figures add up correctly across a multi company selection.
* Company Color: a SWITCH measure that gives each company one colour on every page.

Filtering
* Report pages use the current period, full year values (qtrs equal to 4 for income statement figures), and company level rows (segments and coreg blank), so figures match across pages.

## Report pages
1. Executive Overview: KPI cards, company scorecard with conditional formatting, margin against leverage scatter plot, and key takeaways.
2. Financial Position: revenue, net income, operating cash flow, total assets and total liabilities by company.
3. Profitability and Leverage: net profit margin and debt to assets by company.

![Executive Overview](reports/screenshots/1_executive_overview.jpeg)
![Financial Position](reports/screenshots/2_financial_position.jpeg)
![Profitability and Leverage](reports/screenshots/3_profitability_leverage.jpeg)

## Key findings
* Microsoft combines the highest net margin (40.31%) with the lowest leverage (41.67%).
* Amazon and Walmart lead on revenue but keep only 10.83% and 3.10% as net profit.
* PepsiCo and Apple carry the most debt relative to assets (80.87% and 79.48%).
* Coca-Cola and Apple turn revenue into profit well (27.34% and 26.92%).

## Download the Power BI file
The .pbix is 192 MB, which is too large for the repository. Download it from the latest release: https://github.com/Mwauramos/finance-bi-dashboard/releases/latest

## Limitations
* One latest filing per company, with fiscal year ends that differ.
* Debt to assets uses total liabilities, so it is not a pure debt measure.
* Capital structures differ by sector, so compare leverage within industries with care.

## Repository structure
* data/reference: company reference table
* documentation: notes on queries and measures
* reports: exported PDF and screenshots
* powerbi: Power BI file (available through Releases)
