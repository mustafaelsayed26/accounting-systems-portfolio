# DAX Measures — Power BI Finance Dashboard

```dax
Total Sales = SUM(Sales[Sales])
Total COGS = SUM(Sales[COGS])
Gross Profit = [Total Sales] - [Total COGS]
Gross Margin % = DIVIDE([Gross Profit], [Total Sales])
Total Expenses = SUM(Sales[Expenses])
Net Profit = [Gross Profit] - [Total Expenses]
Net Margin % = DIVIDE([Net Profit], [Total Sales])
Invoices = SUM(Sales[Invoices])
Avg Invoice = DIVIDE([Total Sales], [Invoices])
Sales MTD = TOTALMTD([Total Sales], 'Date'[Date])
Sales YTD = TOTALYTD([Total Sales], 'Date'[Date])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
Sales YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
Budget Variance = [Total Sales] - [Budget Sales]
Budget Variance % = DIVIDE([Budget Variance], [Budget Sales])
AR Days = DIVIDE([Receivables], [Total Sales]) * 365
Cash Position = [Bank Balances] + [Cash] - [Credit Due]
```

Model: FactSales joined to DimDate, DimChannel, DimCategory, DimAccount.
All measures respond to slicers (month / channel / category).
