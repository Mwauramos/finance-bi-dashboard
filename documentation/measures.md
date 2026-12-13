\# DAX Measures



All measures live in the Merge1 table. Base measures pick an SEC concept using the tag column, and the company, fiscal year and quarter come from the report's filter context. Total measures add per company values first, so combined figures are correct across a multi company selection.



\## Base measures



Revenue: companies report revenue under different SEC tags, so the measure tries the contract revenue tag first and falls back to the generic Revenues tag.

```

Revenue =

VAR ContractTagRevenue =

&#x20;   CALCULATE(

&#x20;       SUM(Merge1\[value]),

&#x20;       REMOVEFILTERS(Merge1\[tag]),

&#x20;       Merge1\[tag] = "RevenueFromContractWithCustomerExcludingAssessedTax"

&#x20;   )

VAR RevenuesTag =

&#x20;   CALCULATE(

&#x20;       SUM(Merge1\[value]),

&#x20;       REMOVEFILTERS(Merge1\[tag]),

&#x20;       Merge1\[tag] = "Revenues"

&#x20;   )

RETURN

&#x20;   COALESCE(ContractTagRevenue, RevenuesTag)

```



Net Income

```

Net Income =

CALCULATE(

&#x20;   SUM(Merge1\[value]),

&#x20;   REMOVEFILTERS(Merge1\[tag]),

&#x20;   Merge1\[tag] = "NetIncomeLoss"

)

```



Operating Cash Flow

```

Operating Cash Flow =

CALCULATE(

&#x20;   SUM(Merge1\[value]),

&#x20;   REMOVEFILTERS(Merge1\[tag]),

&#x20;   Merge1\[tag] = "NetCashProvidedByUsedInOperatingActivities"

)

```



Total Assets

```

Total Assets =

CALCULATE(

&#x20;   SUM(Merge1\[value]),

&#x20;   REMOVEFILTERS(Merge1\[tag]),

&#x20;   Merge1\[tag] = "Assets"

)

```



Total Liabilities: uses the reported Liabilities tag where a company provides it. Where it does not, liabilities are derived as total assets minus total equity.

```

Total Liabilities =

VAR DirectLiabilities =

&#x20;   CALCULATE(

&#x20;       SUM(Merge1\[value]),

&#x20;       REMOVEFILTERS(Merge1\[tag]),

&#x20;       Merge1\[tag] = "Liabilities"

&#x20;   )

VAR AssetsAmount =

&#x20;   CALCULATE(

&#x20;       SUM(Merge1\[value]),

&#x20;       REMOVEFILTERS(Merge1\[tag]),

&#x20;       Merge1\[tag] = "Assets"

&#x20;   )

VAR EquityIncludingNCI =

&#x20;   CALCULATE(

&#x20;       SUM(Merge1\[value]),

&#x20;       REMOVEFILTERS(Merge1\[tag]),

&#x20;       Merge1\[tag] = "StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest"

&#x20;   )

VAR EquityAmount =

&#x20;   COALESCE(

&#x20;       EquityIncludingNCI,

&#x20;       CALCULATE(

&#x20;           SUM(Merge1\[value]),

&#x20;           REMOVEFILTERS(Merge1\[tag]),

&#x20;           Merge1\[tag] = "StockholdersEquity"

&#x20;       )

&#x20;   )

RETURN

&#x20;   COALESCE(DirectLiabilities, AssetsAmount - EquityAmount)

```



\## Ratio measures



Net Profit Margin: net income as a share of revenue.

```

Net Profit Margin =

DIVIDE(\[Net Income], \[Revenue])

```



Debt to Assets: total liabilities as a share of total assets.

```

Debt to Assets =

DIVIDE(\[Total Liabilities], \[Total Assets])

```



\## Combined total measures



The Revenue measure falls back from one tag to another, so across several companies it can pick one tag for the whole selection and drop companies that report under the other. In the Executive Overview, the combined revenue card first showed 2.17T, which excluded PepsiCo and Coca-Cola. Summing per company values first fixed it, giving 2.31T, which matches the sum of the individual company figures.



Revenue Total

```

Revenue Total =

SUMX(VALUES(Merge1\[Short Name]), \[Revenue])

```



Net Profit Margin Total

```

Net Profit Margin Total =

DIVIDE(

&#x20;   SUMX(VALUES(Merge1\[Short Name]), \[Net Income]),

&#x20;   \[Revenue Total]

)

```



Debt to Assets Total

```

Debt to Assets Total =

DIVIDE(

&#x20;   SUMX(VALUES(Merge1\[Short Name]), \[Total Liabilities]),

&#x20;   SUMX(VALUES(Merge1\[Short Name]), \[Total Assets])

)

```



\## Formatting measure



Company Color: gives each company one colour on every page.

```

Company Color =

SWITCH(

&#x20;   SELECTEDVALUE(Merge1\[Short Name]),

&#x20;   "Amazon", "#118DFF",

&#x20;   "Apple", "#12239E",

&#x20;   "Coca-Cola", "#E66C37",

&#x20;   "Microsoft", "#6B007B",

&#x20;   "PepsiCo", "#E044A7",

&#x20;   "Walmart", "#744EC2",

&#x20;   "#999999"

)

```

