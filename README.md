# 🏥 Patient Wait List Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

> An operational Power BI dashboard built to increase visibility into patient wait lists at Menford Hospital — helping management prioritise care delivery and reduce preventable mortality.

---

## 📌 Business Problem

Research at Menford Hospital revealed that **35% of overall hospital mortality** is linked to patients awaiting medical care — not the conditions themselves, but the wait. Without a centralised view of the wait list, clinical teams had no structured way to identify high-risk patients, prioritise resources, or track trends over time.

This dashboard was built to solve that gap.

---

## 🎯 Objective

To provide hospital management and clinical leads with a single, interactive view of the patient wait list — broken down by case type, age group, medical specialty, and wait duration — enabling faster, evidence-based prioritisation decisions.

---

## 📊 Dashboard Pages

### Page 1 — Summary View
High-level executive overview designed for management and clinical leads.

![Summary Dashboard](05_Screenshots/Summary%20-%20Patient%20Wait%20List%20-%20Power%20BI.png)

**Key visuals:**
- **Total Wait List KPI cards** — Latest Month vs. Prior Year Latest Month (YoY comparison)
- **Case Type Split** — Donut chart showing Outpatient / Day Case / Inpatient breakdown
- **Key Indicators chart** — Average or Median wait volumes by Time Band and Age Profile (toggle between both)
- **Top 5 Specialties** — Ranked list of specialties with the highest patient wait volumes
- **Monthly Trend lines** — Day Case & Inpatient vs. Outpatient volume trends from Jan 2018 – Mar 2021

---

### Page 2 — Detailed View
Operational drill-down grid for clinical and operations teams.

![Detailed Dashboard](05_Screenshots/Detail%20-%20Patient%20Wait%20List%20-%20Power%20BI.png)

**Key visuals:**
- **Matrix grid** — Archive Date × Age Profile × Time Band showing Day Case, Inpatient, Outpatient, and Total counts
- **Row-level drill-through** — Expand any month to see breakdown by age group and wait band
- **Granular filtering** — Age Profile and Time Bands slicers available on this page

---

## 🔍 Key Insights

- The total wait list grew from **~640K (Jan 2018)** to **~709K (latest month)** — a significant YoY increase of ~10.8%
- **Outpatients dominate** the wait list, accounting for approximately 72.5% of all cases
- **18+ Months wait band** carries a disproportionately high volume across all age groups — a critical priority area
- **Accident & Emergency** and **Paed Cardiology** show the highest average specialty wait volumes
- The **16–64 age group** accounts for the largest share of the outpatient backlog across all time bands

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Report building, data modelling, DAX |
| Power BI Service | Uploading Dashboard to the cloud
| Power Query (M) | Data ingestion, cleaning, appending tables |
| DAX | Calculated measures, time intelligence, toggle logic |
| Microsoft Excel / CSV | Source data format |
| GitHub | Version control and portfolio hosting |

---

## 📁 Data Model

The model follows a **star schema**:

```
Inpatient Data     ──┐
                     ├──► All_Data (Fact Table)
Outpatient Data    ──┘         │
                               ├──► Mapping Specialty
                               └──► Calculation Method
```

| Table | Type | Key Columns |
|---|---|---|
| `All_Data` | Fact | `Archive_Date`, `Specialty_HIPE`, `Specialty_Name`, `Case Type`, `Adult_Child`, `Age_Profile`, `Time_Bands`, `Total`|
| `Mapping Specialty` | Dimension | `Specialty`, `Specialty_Group` — maps specialty names to broader groups |
| `Calculation Method` | Support | `Calc Method` — drives the Average / Median toggle |

- **All_Data** — unified fact table created by appending the Inpatient and Outpatient source files in Power Query. One row = one combination of `Archive_Date` + `Case_Type` + `Speciality_Name` + `Age_Profile` + `Time_Bands`.
- **Dim_Date** — dedicated Date table marked as a Date Table in Power BI, enabling full DAX time intelligence support.
- **Mapping Specialty** — single lookup table that maps `Specialty_Name` to a `Specialty_Group` for higher-level filtering.
- **Calculation Method** — single-column support table (`Average` / `Median`) used by `SELECTEDVALUE()` to power the toggle measure.

---

## 📐 DAX Measures

| Measure | Description |
|---|---|
| `Latest Month Wait List` | Total patients on the wait list in the most recent archive month |
| `PY Latest Month Wait List` | Same metric for the equivalent month in the prior year |
| `Average Wait List` | Average patient count across the selected filter context |
| `Median Wait List` | Median patient count — toggled against Average via button selection |
| `Avg/Median Toggle` | Dynamic measure that switches between Average and Median based on button state |
| `Dynamic Title` | Updates the Key Indicators chart title to reflect the current Average / Median selection |
| `No Data Left` | Displays a "No Data for Selected Criteria" message when the left trend chart returns blank |
| `No Data Right` | Displays a "No Data for Selected Criteria" message when the right trend chart returns blank |

> Full measure formulas are documented in [`04_DAX/DAX_Measures.md`](04_DAX/DAX_Measures.md)

---

## 🗂️ Dataset

| Field | Detail |
|---|---|
| Source | Kaggle — NHS (National Health Service) publicly available wait list dataset |
| Period | January 2018 – March 2021 (39 monthly snapshots) |
| Tables | Inpatient wait list, Outpatient wait list |
| Key Fields | `Archive_Date`, `Specialty_HIPE`, `Speciality_Name`, `Case_Type`, `Adult_Child`, `Age_Profile`, `Time_Bands`, `Total` |
| PII | None — all data is aggregated at specialty/age/time band level |
| Licence | Public domain — suitable for educational and portfolio use |

---

## ✨ Features

- **Average / Median toggle** — switch the Key Indicators chart between average and median without navigating away
- **Date range slider** — dynamically filter all visuals across the full 2018–2021 period
- **Cross-page slicers** — Case Type and Speciality Name apply to both pages
- **Page 2 slicers** — Age Profile and Time Bands slicers available on the Detailed page only
- **Expandable matrix** — drill into any archive month by age profile and time band
- **Dark theme** — consistent, professional dark UI optimised for presentation

---

## 📂 Project Structure

```
patient-waitlist-dashboard/
│
├── 01_Definition/
│   └── Menford_Hospital_WaitList_Phase1_Brief.docx
│
├── 02_Data/
│   └── raw/
│       ├── inpatient_data.csv
│       └── outpatient_data.csv
│
├── 03_PowerBI/
│   └── PatientWaitList_Dashboard_v1.0.pbix
│
├── 04_DAX/
│   └── DAX_Measures.md
│
├── 05_Screenshots/
│   ├── Summary - Patient Wait List - Power BI.png
│   └── Detail - Patient Wait List - Power BI.png
│
│
└── README.md
```

---

## 💡 What I Learned

- **Power Query append pattern** — combining two structurally identical source tables (Inpatient and Outpatient) into a single unified fact table using Append Queries, avoiding duplicate work and keeping the model clean
- **Star schema discipline** — separating the Date dimension from the fact table and marking it as a Date Table is essential for DAX time intelligence functions to work correctly
- **DAX toggle measures** — using `SELECTEDVALUE()` to build a single dynamic measure that switches between Average and Median based on a button selection, without needing separate visuals
- **Time intelligence with SAMEPERIODLASTYEAR** — understanding how the Date table relationship enables year-over-year comparisons without manual date filtering
- **Dashboard hierarchy** — designing a two-page layout where Page 1 serves executive decision-making (summary, trends, rankings) and Page 2 serves operational needs (granular data, drill-through), rather than putting everything on one crowded page

---

## 🔗 Live Demo

> 📺 **[View the interactive dashboard on NovyPro](#)** ← *(replace with your NovyPro link after publishing)*

---

## 👤 Author

**Randy Sekyere**
Electrical & Electronics Engineer | PMP Certified | Data Analyst
📍 Accra, Ghana

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](www.linkedin.com/in/randysekyere)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat&logo=github)](https://github.com/Randy-22)

---

## 📄 Licence

This project uses a publicly available NHS dataset. The `.pbix` file, documentation, and visualisation design are original work and free to reference for learning purposes.
