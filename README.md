# B2B Collections Performance Dashboard — BFSI Analytics
**Tools Used:** Power BI | Advanced Excel
**Domain:** Banking, Financial Services & Insurance (BFSI)
**Data:** B2B Business Loan Collections Portfolio — UP & Uttarakhand

---

## Problem Statement
Non-performing assets (NPAs) and delayed collections are among the 
biggest challenges for Indian banks and NBFCs. This project builds 
an interactive Power BI dashboard to track, analyse and visualise 
B2B collections performance across Uttar Pradesh and Uttarakhand — 
enabling data-driven decisions for collection teams and senior leadership.

---

## Dashboard Overview
A fully interactive 6-visual Power BI dashboard with:
- 6 KPI cards for executive summary
- Bucket-wise portfolio ageing analysis
- Monthly recovery rate trend tracking
- Agent performance scorecard with conditional formatting
- State-wise recovery matrix by DPD bucket
- Agency-wise recovery comparison
- 3 interactive slicers for dynamic filtering

---

## Key Business Insights

### 1. Portfolio Health Summary
| Metric                  | Value      |
|-------------------------|------------|
| Total Accounts          | 659        |
| Total Outstanding       | ₹63.31M    |
| Total Recovered         | ₹21M       |
| Total Pending           | ₹48M       |
| Overall Recovery Rate   | 32.59%     |
| Resolved Accounts       | 18         |

### 2. Bucket-wise Portfolio Ageing
- 180+ DPD accounts hold the highest outstanding at ₹34M — 
  indicating a large NPA-stage portfolio requiring escalation
- 91-180 DPD bucket holds ₹27M — critical intervention window 
  before accounts slip into NPA
- 0-30 DPD and 31-60 DPD buckets are minimal — 
  indicating most fresh accounts are being managed well
- Recommendation: Prioritise 91-180 DPD bucket for immediate 
  outreach to prevent further NPA slippage

### 3. Monthly Recovery Rate Trend
- Peak recovery rate achieved in May at 41%
- Dip observed in October at 27% — potential seasonal pattern
- Recovery rate stabilises at 35% in December
- Recommendation: Increase collection activity in Q3 
  (July-October) to counter seasonal dip

### 4. Account Resolution Breakdown
| Status             | Percentage |
|--------------------|------------|
| Partially Resolved | 45.07%     |
| Escalated          | 33.54%     |
| Pending            | 18.66%     |
| Resolved           | 2.73%      |

- 33.54% accounts are escalated — NPA stage requiring 
  legal or settlement intervention
- 45% partially resolved — largest opportunity segment 
  for recovery push
- Recommendation: Focus settlement offers on Partially 
  Resolved accounts to convert to Fully Resolved

### 5. Agent Performance
- Best performer: Priya Sharma — 41.82% recovery rate
- Lowest performer: Pooja Yadav — 25.94% recovery rate
- Performance gap of ~16% between top and bottom agent
- Recommendation: Implement peer learning sessions — 
  share Priya Sharma's approach with lower performers
- Deepak Kumar handles highest outstanding (₹10.28M) 
  with 29.67% recovery — needs targeted support

### 6. State-wise Recovery by DPD Bucket
- UP and Uttarakhand show similar recovery rates 
  at 32.74% and 26.64% respectively
- Uttarakhand underperforms UP across all buckets 
  — needs additional agent allocation
- 0-30 DPD recovery rate is highest at 1857% 
  (accounts fully settled before overdue)
- 91-180 DPD: UP 35.39% vs Uttarakhand 32.09% — 
  consistent gap across states

### 7. Agency Performance
- SilverEdge Collections leads with ₹11.7M recovered
- Apex Recovery Solutions recovered ₹8.6M
- PrimeDebt Services significantly underperforms at ₹0.3M
- Recommendation: Review PrimeDebt Services contract — 
  consider reallocation of accounts to SilverEdge

---

## Recommendations for Collections Leadership
1. Escalate all 180+ DPD accounts (₹34M) to legal/settlement 
   team immediately — recovery window is closing
2. Launch targeted recovery drive for 91-180 DPD bucket (₹27M) 
   — highest ROI intervention window
3. Increase agent headcount in Uttarakhand — 
   consistently underperforms UP across all buckets
4. Review PrimeDebt Services performance — 
   only ₹0.3M recovered vs ₹11.7M by SilverEdge
5. Introduce monthly performance incentives to 
   close the 16% gap between top and bottom agents
6. Plan additional collection drives in October — 
   recovery dips to 27% every year in that month

---

## Dashboard Features
- 6 Interactive KPI Cards — Total Accounts, Outstanding, 
  Recovered, Pending, Recovery Rate, Resolved Accounts
- Bucket-wise Ageing Bar Chart — color coded by risk level
- Monthly Recovery Trend — line chart with data labels
- Account Resolution Donut Chart — 4 status breakdown
- Agent Performance Scorecard — conditional formatting 
  (Green = High, Red = Low recovery rate)
- State-wise Recovery Matrix — UP vs Uttarakhand by DPD bucket
- Agency Comparison Bar Chart
- 3 Slicers — Month, DPD Bucket, Resolution Status

---

## Project Structure
b2b-collections-dashboard/
│
├── COLLECTIONS_POWERBI_READY.xlsx    # Dataset
├── B2B_Collections_Dashboard.pbix    # Power BI file
├── Dashboard_Screenshot.png          # Dashboard preview
└── README.md                         # Project documentation

---

## Tools & Skills Demonstrated
- Power BI Desktop — dashboard design and development
- DAX Measures — DIVIDE, CALCULATE, SUM, COUNT
- Data Modelling — relationships and calculated columns
- Conditional Formatting — traffic light performance indicators
- Advanced Excel — data preparation and cleaning
- BFSI Domain Knowledge — DPD buckets, NPA classification, 
  collections lifecycle, agency management
