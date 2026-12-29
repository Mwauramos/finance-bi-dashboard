# Finance Business Intelligence Dashboard

[Download the Power BI release](https://github.com/Mwauramos/finance-bi-dashboard/releases/latest) · [Preview the executive dashboard](reports/screenshots/1_executive_overview.jpeg)

A three page Power BI report comparing six large US companies (Amazon, Apple, Coca-Cola, Microsoft, PepsiCo and Walmart) on financial performance, financial position, profitability and leverage, built from SEC filings.

**Tools:** Power BI, Power Query, DAX, data modelling

**Data:** SEC Financial Statement Data Sets (annual 10-K filings)

![Executive Overview](reports/screenshots/1_executive_overview.jpeg)

## Business question
How do these companies compare on size, profitability and balance sheet strength, and which ones combine high margins with low leverage?

## Key findings
* Microsoft combines the highest net margin (40.31%) with the lowest leverage (41.67%).
* Amazon and Walmart lead on revenue but keep only 10.83% and 3.10% as net profit.
* PepsiCo and Apple carry the most debt relative to assets (80.87% and 79.48%).
* Coca-Cola and Apple turn revenue into profit well (27.34% and 26.92%).

## Report pages
1. **Executive Overview (shown above):** KPI cards, a company scorecard with conditional formatting, a margin against leverage scatter plot, and key takeaways.
2. **Financial Position:** revenue, net income, operating cash flow, total assets and total liabilities by company.
3. **Profitability and Leverage:** net profit margin and debt to assets by company.

![Financial Position](reports/screenshots/2_financial_position.jpeg)
![Profitability and Leverage](reports/screenshots/3_profitability_leverage.jpeg)

A PDF export of the report is in [reports/Finance_BI_Dashboard.pdf](reports/Finance_BI_Dashboard.pdf).

## Data source
SEC Financial Statement Data Sets (sub, num, pre and tag files) for the quarters 2025q4, 2026q1 and 2026q3, downloaded from the SEC website. The three quarters are combined, then filtered to annual filings (form 10-K) for six companies, identified by CIK. Fiscal years in the data span 2025 to 2026, and fiscal year ends differ between companies, so figures are not aligned to a single calendar year.

The raw files are not stored in this repository because of their size. Download them from the SEC Financial Statement Data Sets page and place them in data/raw.

## Skills demonstrated

**Power Query**
* Combined the quarterly sub tables (SUB_2025q4, SUB_2026q1, SUB_2026q3) into SUB_10K, filtered to form 10-K and the six target CIKs.
* Combined the quarterly num tables (NUM_2025q4, NUM_2026q1, NUM_2026q3) into NUM_all using Table.Combine.
* Built a company reference table (name, ticker, CIK, industry) and fixed its headers.
* Matched filings to companies on CIK, handling the CIK data type so the join succeeded.
* Mapped formal company names to short display names.

**Data modelling**
* Merge1 combines filing values with the company reference table through the CIK key.

**DAX**
* Base measures select SEC concepts using the tag column: Revenue, Net Income, Operating Cash Flow, Total Assets and Total Liabilities.
* Revenue prefers the contract revenue tag and falls back to the generic Revenues tag, because companies report revenue under different tags. Where a company reports both (Walmart), it uses the contract tag, which avoids double counting.
* Total Liabilities uses the reported Liabilities tag where available and derives it as total assets minus equity otherwise.
* Ratios: Net Profit Margin and Debt to Assets.
* Combined totals use SUMX over companies, so figures add up correctly across a multi company selection.
* Company Color is a SWITCH measure that gives each company one colour on every page.

**Report design**
* Consistent layout on a custom canvas, with a navy banner, card style visuals and one colour per company across all pages.
* Conditional formatting, data bars and a scatter plot with company labels.
* Page filters on the current period, full year values (qtrs equal to 4 for income statement figures) and company level rows (segments and coreg blank), so figures match across pages.

## Key DAX measures

Net Profit Margin and Debt to Assets:
```
Net Profit Margin =
DIVIDE([Net Income], [Revenue])

Debt to Assets =
DIVIDE([Total Liabilities], [Total Assets])
```

The main modelling fix: measures that are correct per company can still give wrong combined totals. Amazon, Apple, Microsoft and Walmart report revenue under the contract revenue tag, while Coca-Cola and PepsiCo report it only under Revenues. With all companies selected, the contract tag returned a value, so the fallback to Revenues never ran and the combined card showed 2.17T, leaving out Coca-Cola and PepsiCo. Summing per company values first gave 2.31T, which matches the sum of the individual figures.
```
Revenue Total =
SUMX(VALUES(Merge1[Short Name]), [Revenue])
```

Full formulas for every measure are in [documentation/measures.md](documentation/measures.md).

## Limitations
* One latest filing per company, with fiscal year ends that differ.
* Revenue uses the contract revenue tag where a company reports it. For Walmart this is 706.4bn, about 6.8bn below its total revenues tag (713.2bn), which likely includes membership and other income. Using total revenues would change Walmart's margin from 3.10% to 3.07% and leave all rankings unchanged.
* Total liabilities is reported directly where available and derived as total assets minus equity otherwise.
* Debt to assets uses total liabilities, so it is not a pure debt measure.
* Capital structures differ by sector, so compare leverage within industries with care.

## Download the Power BI file
The .pbix is 192 MB, which is too large for the repository. Download it from the [latest release](https://github.com/Mwauramos/finance-bi-dashboard/releases/latest) and open it with Power BI Desktop.

## Repository structure
* data/reference: company reference table
* documentation: DAX measures with explanations
* reports: exported PDF and screenshots
* Power BI file: available through Releases
