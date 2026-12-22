# Financial Statements of Major Companies (2009–2023) — Excel Dashboard

An interactive Microsoft Excel dashboard and financial analysis workbook built on the Kaggle dataset **Financial Statements of Major Companies (2009–2023)** (`rish59/financial-statements-of-major-companies2009-2023`). It combines PivotTables, slicers, dynamic KPI cards, multi-chart visualizations, and formula-driven helper columns (`VLOOKUP`, `XLOOKUP`, `SUMIF`, `SUMIFS`).

## Dataset
- **Source:** [Kaggle — Financial Statements of Major Companies (2009–2023)](https://www.kaggle.com/datasets/rish59/financial-statements-of-major-companies2009-2023)
- **Scope:** Longitudinal financial metrics across major companies and sectors (`BANK`, `ELEC`, `Finance`, `FinTech`, `FOOD`, `IT`, `LOGI`, `Manufacturing`, etc.) from 2009 to 2023.
- **Key Fields:** Company, Year, Category, Revenue, Gross Profit, Net Income, Market Cap (in B USD), Number of Employees, Net Profit Margin, Inflation Rate (in US), and Current Ratio.

## Dashboard Overview
- **Interactive Filter:** `Category` slicer connected across PivotTables and charts.
- **KPI Cards (Left Panel):**
  - **Avg. Net Income:** `$12.28K`
  - **Total Revenue:** `$12.21M`
  - **Market Cap:** `$54,354.29B`
- **Charts & Visuals:**
  - Company-wise Net Income *(Column Chart)*
  - Category-wise Number of Employees *(Pie Chart)*
  - Category-wise Market Cap in B USD *(Line Chart)*
  - Company-wise Revenue, Net Income, and Number of Employees *(Bar Chart)*
  - Year-wise Gross Profit and Average of Revenue *(Combo Chart)*
  - Year-wise Inflation Rate and Current Ratio *(Clustered Column Chart)*

## Key Formulas Used

*(Uses comma `,` syntax for standard Excel locales; replace with `;` if your regional settings require semicolons.)*

### 1. Dynamic KPI Card Labels (Two-Line with `Wrap Text`)
```excel
="Avg. Net Income:" & CHAR(10) & "$" & TEXT(AN4/1000, "0.00") & "K"
="Total Revenue:" & CHAR(10) & "$" & TEXT(AO4/1000000, "0.00") & "M"
="Market Cap:" & CHAR(10) & "$" & TEXT(AP4, "#,##0.00") & "B"
