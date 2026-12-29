# Amazon Sales Intelligence Dashboard (Excel)

An interactive Excel dashboard built from 100 raw Amazon sales orders, completed as part of my Data Analytics training with Career247.

## Business questions
- Which category and region drive the most revenue?
- Which region cancels the most orders?
- How fast are orders delivered?

## What I did
- Data cleaning: date formats, extra spaces, standardised Region / Payment Method / Delivery Status, tagged cancelled orders
- XLOOKUP to match customer IDs to names; IFERROR for missing delivery dates
- Delivery Performance flag (Fast = delivered within 2 days)
- Pivot Tables with calculated field (Effective Sales = delivered orders only)
- Pivot Charts, Slicers (Region, Payment Method, Delivery Status), Timeline for months, KPI cards

## Key findings
- Electronics is the top category (about 15.2K revenue)
- North has the highest sales but also the highest cancellation rate (40%)
- Only 34 of 100 orders were delivered; gross sales 35.3K vs delivered sales 13.7K
- 11 of 34 delivered orders arrived within 2 days

## Recommendations
- Audit delivery partners in high-cancellation regions
- Add real-time tracking for in-transit orders

## Tools
Excel (XLOOKUP, IFERROR, DATEDIF, Pivot Tables, Pivot Charts, Slicers, Timeline, Conditional Formatting)

## Files
- `Amazon Sales Intelligence Dashboard.xlsx`: full workbook
- `dashboard.png`: dashboard preview

## Author
Souvik Roy | https://www.linkedin.com/in/souvik-roy-4514383a7/
