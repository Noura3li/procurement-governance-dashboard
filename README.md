# Procurement Governance Command Center

A 14-page Power BI project covering procurement spend, savings, supplier performance, risk, compliance and approval SLAs, with business and system analysis.

![Executive overview](screenshots/page-01.png)

## Data
Source: [Procurement KPI Analysis Dataset](https://www.kaggle.com/datasets/shahriarkabir/procurement-kpi-analysis-dataset) by shahriarkabir on Kaggle (777 purchase orders, 11 columns, 5 suppliers).

The data was processed with Python (pandas) to convert USD to SAR (x 3.75), calculate savings, defect rate and lead time, and add governance fields. **Department, approval days and related governance fields are derived or assumed for this portfolio project. This is not real data from a Saudi organisation.**

## Key findings
- 262 high-risk orders (33.72%)
- 238 orders exceeded the approval SLA (30.63%)
- 137 non-compliant orders (compliance rate 82.37%)
- High-risk rates are highest at Delta_Logistics (85.38%) and Beta_Supplies (52.56%)
- Total spend SAR 156.69M and savings SAR 13.65M (cancelled orders excluded)

## Business rules
- Approval tiers: Tier 1 below 50K SAR, Tier 2 50K-250K, Tier 3 above 250K
- SLA: Tier 1 up to 2 days, Tier 2 up to 7, Tier 3 up to 14
- High risk: non-compliant, or defect rate above 10%

## Note on SLA status
The dashboard uses the Power BI column `SLA_Status_New`, based on the rules above. The `Approval_SLA_Status` column in the cleaned CSV comes from an earlier rule in the script (more than 3 days) and is not used.

The script generates approval days randomly by tier (seed 42), and clears one delivery date that was earlier than its order date.

## Files
- `etl/`: Python cleaning script (run it from inside `etl/`)
- `dashboard/`: Power BI file, PDF export and theme
- `data/`: source and cleaned CSV files
- `screenshots/`: all 14 report pages

## Screenshots
![Spend and savings](screenshots/page-02.png)
![Supplier scorecard](screenshots/page-03.png)
![Approvals and SLA](screenshots/page-04.png)
![Risk and compliance](screenshots/page-05.png)

## Tools
Power BI, DAX, Python (pandas)
