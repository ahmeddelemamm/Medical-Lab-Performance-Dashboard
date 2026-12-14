# Medical Lab Performance Dashboard

![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/status-final-13A89E)

A three-page business intelligence dashboard for a medical laboratory network, built end to end: data audit, feature engineering, KPI design and dashboard design.

> **Final project** of the Data Analysis internship at **NextGen Institute**.

**3,000 lab orders · 1,480 patients · 4 branches · Jun 1 – Nov 30, 2026**

**[Open the live dashboard](https://datastudio.google.com/reporting/bedd0868-b727-4a65-9711-d63b5744367b)**

---

## Why this project

A lab network leadership team usually asks three questions, and each one needs its own view of the same data:

| Audience | Question | Page |
|---|---|---|
| Executive | How is the business doing overall? | **Executive** |
| Operations | Where are we slow, and what does it cost us in patient satisfaction? | **Operations** |
| Finance | Where does revenue come from, and where does it leak through discounts? | **Finance** |

The dashboard answers each question on its own page, with shared filters (date range and branch) and one-click navigation between pages.

---

## Dashboard preview

| Executive | Operations | Finance |
|---|---|---|
| ![Executive](Images/Executive.png) | ![Operations](Images/Operations.png) | ![Finance](Images/Finance.png) |

A PDF export of all three pages is included: [`Medical_Lab_Performance_Dashboard.pdf`](Medical_Lab_Performance_Dashboard.pdf).

---

## Headline numbers

| Metric | Value |
|---|---|
| Net revenue | **757,126.5 EGP** |
| Orders | **3,000** |
| Unique patients | **1,480** |
| Average order value (AOV) | **252.4 EGP** |
| SLA compliance (on-time orders) | **65.33%** |
| Customer satisfaction (CSAT, rating 4-5) | **71.90%** |
| Total discounts | **117,163.5 EGP (13.77% of gross)** |
| Home visit fee revenue | **23,700 EGP** |

---

## Key findings

1. **Home sample collection is the main source of delays.** 67.1% of home visits miss their turnaround target, versus 28.6% for walk-in patients. Home visits are only 15.8% of orders.
2. **Delays hurt satisfaction badly.** Average rating is **4.76** for on-time results and **2.87** for delayed ones, a gap of about 1.9 points.
3. **The problem is not a branch problem.** Delay rates are similar across the four branches (about 33-37%), so the drivers are visit type and test type, not location.
4. **Short-turnaround tests are delayed most.** Urine Analysis (49.1%) and CBC (43.9%) lead the list. The 15% tolerance is relative to expected time, so the margin on a 2-3 hour test is very small. CBC alone is roughly 23% of all orders.
5. **Mornings run worst.** Delay rate is 38.6% in the morning, 36.9% in the afternoon and 28.2% in the evening. Order volume peaks at 10-11 AM and again at 6-7 PM.
6. **Discounts follow the payer, not the test.** The discount rate is 13.0-14.1% in every test category and 12.9-14.1% in every month. Medical Syndicate receives the largest discount total (45.5K EGP at 30%).
7. **Cash patients are worth more per order.** AOV is 291.7 EGP for cash versus 202.5 EGP for Medical Syndicate. Cash is 52.1% of net revenue (394.7K EGP) and contracted payers are 47.9% (362.4K EGP).
8. **Revenue stepped up in August and then plateaued.** Monthly revenue rose from 116.2K (Jul) to 129.7K (Aug) and has stayed between 128K and 132K since.
9. **Revenue is concentrated.** Ismailia - El Sheikh Zayed generates 308.1K EGP, about 41% of the total. Biochemistry is the largest test category at 362.6K EGP.
10. **Vitamin tests flag abnormal results most often** (61.2% abnormal), and 4.2% of all results are critical.

---

## Dashboard pages

### 1. Executive
Six KPI cards (revenue, orders, unique patients, AOV, SLA compliance, CSAT) and six charts:
monthly revenue and orders, revenue by branch, revenue by test category, top 5 tests, satisfaction of on-time versus delayed orders, and new versus returning patients.

### 2. Operations
Six KPI cards (SLA compliance, delayed orders, average actual turnaround, average delay, home visit share, critical result rate) and six charts:
delay rate by visit type, delay severity, delay rate by test, an orders heatmap by hour and day of week, delay rate by time slot, and abnormal result rate by test category.

### 3. Finance
Six KPI cards (net revenue, gross revenue, total discount, discount rate, home visit fees, contracted share) and six visuals:
revenue versus discount by payment type, monthly revenue with discount rate, revenue by payer group, a test category table with discount rate, AOV by payment type, and home visit fees by month.

**Navigation and filters:** a header with page tabs, plus a date range control and a branch filter shared across all pages.

---

## Data

Source file: [`Lab_data.xlsx`](Lab_data.xlsx), one row per lab order (3,000 rows).

### Original columns (22)

| Group | Columns |
|---|---|
| Order | `Order_ID`, `Order_Date`, `Order_Time`, `Day_of_Week` |
| Patient | `Patient_ID`, `Gender`, `Age`, `Age_Group` |
| Service | `Branch`, `Visit_Type`, `Test_Category`, `Test_Name` |
| Money | `Base_Price_EGP`, `Payment_Type`, `Discount_Pct`, `Home_Visit_Fee_EGP`, `Net_Revenue_EGP` |
| Quality | `Expected_TAT_Hours`, `Actual_TAT_Hours`, `SLA_Status`, `Result_Status`, `Patient_Satisfaction` |

### Data audit (before building anything)

- No missing values and no duplicate `Order_ID`.
- `Net_Revenue_EGP = Base_Price x (1 - Discount%) + Home_Visit_Fee` holds for all 3,000 rows.
- `SLA_Status` is **Delayed** when `Actual_TAT > 1.15 x Expected_TAT` (a 15% tolerance, inferred from the data). A naive "Actual > Expected" check disagrees with the source on 773 rows.
- The dataset has **no cost data**, so the Finance page analyses revenue, discounts and payer mix, not profit or margin.

### Engineered columns (8)

Added in the `for analysis` sheet with Excel formulas, then validated against an independent calculation.

| Column | Purpose |
|---|---|
| `Discount_Amount_EGP` | Converts the discount percentage into a money amount (`Base_Price x Discount_Pct / 100`) |
| `Order_Hour` | Hour of the day, used for the peak-hours heatmap |
| `Time_Slot` | Morning / Afternoon / Evening, with a numeric prefix to keep chart order |
| `Delay_Hours` | `Actual_TAT - Expected_TAT`, so the size of a delay is visible, not only its existence |
| `Delay_Severity` | Within SLA / Minor Delay / Severe Delay (severe means above 1.5x expected time) |
| `Payer_Group` | Cash versus Contracted (insurance and syndicates) |
| `Patient_Type` | New versus Returning, based on the first order seen in the dataset window |
| `Satisfaction_Group` | Satisfied (4-5) / Neutral (3) / Dissatisfied (2) |

---

## Calculated fields (Looker Studio)

Ratios are defined as aggregate formulas, not row-level columns, so they stay correct under any filter.

```
Total Revenue        = SUM(Net_Revenue_EGP)
Orders               = COUNT(Order_ID)
Unique Patients      = COUNT_DISTINCT(Patient_ID)
AOV                  = SUM(Net_Revenue_EGP) / COUNT(Order_ID)

SLA Compliance       = SUM(CASE WHEN SLA_Status = "On-Time" THEN 1 ELSE 0 END) / COUNT(Order_ID)
Delay Rate           = SUM(CASE WHEN SLA_Status = "Delayed" THEN 1 ELSE 0 END) / COUNT(Order_ID)
Delayed Orders       = SUM(CASE WHEN SLA_Status = "Delayed" THEN 1 ELSE 0 END)
Avg Actual TAT       = AVG(Actual_TAT_Hours)
Avg Delay Delayed    = AVG(CASE WHEN SLA_Status = "Delayed" THEN Delay_Hours END)
Home Visit Share     = SUM(CASE WHEN Visit_Type = "Home Sample Collection" THEN 1 ELSE 0 END) / COUNT(Order_ID)

CSAT                 = SUM(CASE WHEN Patient_Satisfaction >= 4 THEN 1 ELSE 0 END) / COUNT(Order_ID)
Avg Sat On-Time      = AVG(CASE WHEN SLA_Status = "On-Time" THEN Patient_Satisfaction END)
Avg Sat Delayed      = AVG(CASE WHEN SLA_Status = "Delayed" THEN Patient_Satisfaction END)
Critical Rate        = SUM(CASE WHEN Result_Status = "Critical" THEN 1 ELSE 0 END) / COUNT(Order_ID)
Abnormal Rate        = SUM(CASE WHEN Result_Status <> "Normal" THEN 1 ELSE 0 END) / COUNT(Order_ID)

Gross Revenue        = SUM(Base_Price_EGP)
Total Discount       = SUM(Discount_Amount_EGP)
Discount Rate        = SUM(Discount_Amount_EGP) / SUM(Base_Price_EGP)
Home Visit Fees      = SUM(Home_Visit_Fee_EGP)
Contracted Share     = SUM(CASE WHEN Payer_Group = "Contracted" THEN Net_Revenue_EGP ELSE 0 END) / SUM(Net_Revenue_EGP)

Day (sort key)       = CASE WHEN Day_of_Week = "Saturday" THEN 1 WHEN Day_of_Week = "Sunday" THEN 2
                       WHEN Day_of_Week = "Monday" THEN 3 WHEN Day_of_Week = "Tuesday" THEN 4
                       WHEN Day_of_Week = "Wednesday" THEN 5 WHEN Day_of_Week = "Thursday" THEN 6 ELSE 7 END
```

---

## Design decisions

- **One report, three pages.** Shared theme, shared filters, one link to send.
- **One question per page.** Each chart title states the finding, not only the chart type.
- **Consistent color meaning.** Teal for financial and good outcomes, blue for volume, amber for quality warnings, red for delays only.
- **Local week order.** Days run Saturday to Friday to match the working week in Egypt.
- **Verified numbers.** Every KPI on the dashboard was cross-checked against an independent calculation in Python (pandas).

---

## Limitations

- Six months of data only, so comparisons are month over month, not year over year.
- No cost data, so profitability and margin are out of scope.
- `Patient_Type = New` means the patient's first order inside this dataset window, not necessarily a first-ever visit.
- The Severe Delay threshold (1.5x expected time) is an analyst choice, not a field in the source data.

---

## Repository structure

```
.
├── README.md
├── Lab_data.xlsx                              # dataset (raw + engineered columns)
├── Medical_Lab_Performance_Dashboard.pdf      # 3-page export of the dashboard
└── Images/                                    # dashboard screenshots
```

---

## Tools

Google Looker Studio (formerly Google Data Studio) · Google Sheets · Microsoft Excel · Python (pandas) for validation

---

## Author

**Ahmed Ibrahim Elemam**
Computer and Automatic Control Engineering, Tanta University
Data Analysis · SQL · Python · Power BI
Final project, Data Analysis internship at NextGen Institute

Feedback and questions are welcome through GitHub issues.
