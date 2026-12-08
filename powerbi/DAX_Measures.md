# Key DAX Measures for Sales Performance Dashboard

## Core KPIs
```dax
Total Sales = SUM(Sales[sales])
Total Profit = SUM(Sales[profit])
Order Count = DISTINCTCOUNT(Sales[order_id])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
Average Order Value = DIVIDE([Total Sales], [Order Count], 0)
```

## Time Intelligence
```dax
Sales YTD = TOTALYTD([Total Sales], Calendar[Date])
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Calendar[Date]))
Sales YoY % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
```

Full details available in the original project structure.
