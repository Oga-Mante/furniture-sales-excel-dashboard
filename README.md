# Furniture Sales Dashboard (Excel)

An Excel dashboard built on 2,121 furniture order lines from the Superstore sample data (2014 to 2017). It asks one question: is heavy discounting wiping out the profit?

![Furniture sales dashboard](Dashboard.png)

## Key Findings
- Sales of $742K over 2014 to 2017 turned into only $18.5K of profit, a 2.5% margin.
- Discounts of 20% or more sit on 54% of order lines. Those lines lost $48.2K, a margin of minus 11.7%. Smaller discounts earned $66.7K, a margin of 20.2%.
- 97% of loss making lines carry a discount of 20% or more.
- Tables lost $17.7K over the four years, and in 2017 Tables lost $8.1K and Bookcases $0.6K, while Chairs and Furnishings stayed profitable.
- In 2017, sales grew 8.3% and quantity grew 11.1%, but profit fell 56.6%.
- California is the top state with 21% of sales. California, New York and Texas together make up 42%.
- September to December brings in 55% of sales. December is the peak month at $121.8K, against $15.8K in February.
- Central is the only region that loses money (minus $2.9K on $163.8K of sales). West is the largest region and the most profitable.
- Standard Class is 59% of shipments, and the average delivery takes 3.9 days.

## Recommendations
1. Cap discounts at 20%.
2. Review table pricing and discounts first, since Tables lose the most.
3. Plan stock and staffing for September to December.
4. Look into why Central loses money.

## What is in the Workbook
- **Raw data**, the original 2,121 rows as received
- **Furniture**, the cleaned data with a discount band column added
- **Pivot tables**, ten pivot tables behind the charts
- **Dashboard**, the dashboard with slicers for customer segment and region
- **Executive Summary**, findings and recommendations

## Data Cleaning
- Corrected 755 order dates that had been read with the day and month swapped. In the raw data, 355 orders showed a ship date before the order date. After cleaning there are none.
- Converted 1,289 ship dates that were stored as text into real dates.
- Added a discount band (under 20%, and 20% or more) to compare margins.

## How to View
Download `Furniture_Sales.xlsx` and open it in the desktop version of Excel. The map chart, the KPI cards and the slicers do not display in Excel for the web or in OneDrive's preview, so use the screenshot above if you cannot open the file.

## Data Source
Superstore sample data (furniture category), the sample dataset that comes with Tableau. It is sample data, not a real company.

## Tools
Excel (PivotTables, slicers, INDEX MATCH, nested IF, charts)

## Author
Obioma God'swill Nnaemeka, Data Analyst and Economist
LinkedIn: https://www.linkedin.com/in/obioma-nnaemeka-48862b390/
