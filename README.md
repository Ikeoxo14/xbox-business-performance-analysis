# Xbox Business Performance Analysis

**Author: Ikechukwu Ralph Okoroafor**

## Interactive Dashboard

[View the live Xbox dashboard in Power BI](https://app.powerbi.com/view?r=eyJrIjoiZThjYzJmOWEtNWU1Mi00MGY5LThjNDItNGRmMWRlNTY1YTU4IiwidCI6ImY2YjZkZDViLWYwMmYtNDQxYS05OWEwLTE2MmFjNTA2MGJkMiIsImMiOjZ9)

An independent portfolio project analyzing Microsoft Gaming performance from FY2022 through FY2026 using Excel, Power BI, and DAX.

The analysis examines gaming revenue trends, Xbox hardware and content/services growth, and gaming's contribution to Microsoft's total revenue.

## Dashboard

![Xbox Business Performance Dashboard](xbox-business-overview.png)

## FY2026 Results

| Metric | Result |
|---|---:|
| Gaming revenue | $21.79 billion |
| Gaming revenue growth | -7.10% |
| Gaming share of Microsoft revenue | 6.57% |
| Xbox content/services revenue growth | -5% |
| Xbox hardware revenue growth | -29% |
| Microsoft total revenue growth | 17.79% |

## Key Findings

- **Gaming revenue declined after its FY2025 peak.** Revenue increased from $16.23 billion in FY2022 to $23.46 billion in FY2025, then declined to $21.79 billion in FY2026.
- **Gaming and Microsoft followed different growth paths in FY2026.** Gaming revenue declined 7.10%, while Microsoft's total revenue increased 17.79%. Gaming's share of company revenue decreased from 8.33% to 6.57%.
- **Both gaming revenue categories declined in FY2026.** Hardware revenue decreased 29%, while content/services revenue decreased 5%.
- **Acquisitions affected historical growth.** In FY2024, content/services revenue increased 50%. Microsoft attributed 44 percentage points of that growth to the Activision Blizzard acquisition.

## Tools and Workflow

### Excel
- Organized annual revenue, growth disclosures, and source references.
- Used XLOOKUP to connect the input tables.
- Calculated gaming revenue growth, Microsoft revenue growth, and gaming's share of total revenue.
- Created a combined analysis table for Power BI.

### Power Query
- Imported the Excel analysis table.
- Assigned numeric data types to revenue, fiscal-year, and growth fields.

### Power BI and DAX
- Created five KPI measures and a fiscal-year label.
- Used MAX, CALCULATE, DIVIDE, SUM, and FORMAT.
- Built an annual revenue line chart and a clustered column chart comparing hardware with content/services growth.
- Designed measures to display the latest fiscal year within the current filter context.

## Data and Methodology

- **Coverage:** Five annual observations, FY2022–FY2026.
- **Fiscal calendar:** Microsoft fiscal years end June 30.
- **Units:** Source revenue is recorded in USD millions; dashboard gaming revenue is displayed in USD billions.
- **Growth calculations:** Gaming and Microsoft YoY growth are calculated from reported revenue. Hardware and content/services growth use Microsoft's reported, rounded percentages.
- **Baseline:** Calculated YoY growth begins in FY2023 because the revenue table starts in FY2022. FY2022 hardware and content/services growth come from Microsoft's disclosures.
- **Scope:** This project evaluates revenue and growth. Reported growth includes acquisition effects, and the dataset contains no Xbox-specific operating-profit figures.

## Project Files

| File | Purpose |
|---|---|
| [Excel workbook](Xbox_Business_Performance_Analysis.xlsx) | Source data, calculations, and references |
| [Power BI report](Xbox_Business_Performance_Analysis.pbix) | Interactive Business Overview report |
| [Dashboard image](xbox-business-overview.png) | Report preview |

## How to Explore

1. Open the dashboard image for a quick overview.
2. Download the Excel workbook to review the Annual_Data, Growth_Data, Analysis, and Sources sheets.
3. Download and open the PBIX file in Power BI Desktop.
4. Select a fiscal year on a chart to explore that year's KPIs.
5. To refresh the report, update the Excel file location in Power BI's Data source settings.

## Sources

Microsoft Investor Relations:

- [FY2022 Annual Report](https://www.microsoft.com/investor/reports/ar22/)
- [FY2023 Annual Report](https://www.microsoft.com/investor/reports/ar23/)
- [FY2024 Annual Report](https://www.microsoft.com/investor/reports/ar24/)
- [FY2025 Annual Report](https://www.microsoft.com/investor/reports/ar25/)
- [FY2026 Annual Report](https://www.microsoft.com/investor/reports/ar26/)

This is an independent analysis of publicly available financial disclosures.
