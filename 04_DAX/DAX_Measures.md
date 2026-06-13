# DAX Measures — Patient Wait List Dashboard

**Project:** Menford Hospital — Patient Wait List Dashboard
**Author:** Randy Sekyere
**Last Updated:** June 2026
**Power BI File:** `PatientWaitList_Dashboard_v1.0.pbix`

---

## How to Use This Document

Every DAX measure used in this report is documented here with:
- The full formula
- What it calculates and why
- Which visuals it powers
- Any dependencies or notes

This file is the single source of truth for all business logic in the model.

---

## Table of Contents

1. [Core Measures](#1-core-aggregations)
2. [Time Intelligence — Year-on-Year](#2-time-intelligence--year-on-year)
3. [Toggle Measures — Average vs Median](#3-toggle-measures--average-vs-median)
4. [Dynamic / Switch Measures](#4-dynamic--switch-measures)
5. [Conditional / Validation Measures](#5-conditional--validation-measures)

---

## 1. Core Aggregations

These are the foundational measures. Everything else builds on top of them.

---

### Total Wait List

```dax
Total Wait List =
SUM ( All_Data[Total] )
```

**Purpose:** Sums all patient wait list entries across the full filtered context. This is the base measure — it respects all slicer selections (Case Type, Speciality, Date, Age Profile, Time Band).

**Used on:** Detailed grid totals, KPI cards, trend charts
**Dependencies:** `All_Data[Total]`

---

### Average Wait List

```dax
Average Wait List =
AVERAGE ( All_Data[Total] )
```

**Purpose:** Calculates the average number of patients per row across the filtered context. Used in the Key Indicators chart to show typical wait volumes by Time Band and Age Profile.

**Used on:** Page 1 — Key Indicators chart (when Average is selected)
**Dependencies:** `All_Data[Total]`
**Note:** Paired with `Median Wait List` and controlled by the `Avg/Median Toggle` measure.

---

### Median Wait List

```dax
Median Wait List =
MEDIAN ( All_Data[Total] )
```

**Purpose:** Returns the median patient count across the filtered context. Median is less sensitive to extreme outliers than average — useful when one specialty or time band has unusually high volumes that would skew the average.

**Used on:** Page 1 — Key Indicators chart (when Median is selected)
**Dependencies:** `All_Data[Total]`
**Note:** Paired with `Average Wait List` and controlled by the `Avg/Median Toggle` measure.

---

## 2. Time Intelligence — Year-on-Year

These measures rely on the `Dim_Date` table being correctly marked as a **Date Table** in Power BI. Without that, `SAMEPERIODLASTYEAR` will not function correctly.

---

### Latest Month Wait List

```dax
Latest Month Wait List = 
VAR LatestMonth = MAX(All_Data[Archive_Date])
RETURN
    CALCULATE(SUM(All_Data[Total]),
    All_Data[Archive_Date] = LatestMonth
    ) + 0
```

**Purpose:** Returns the total wait list count for the single most recent month in the dataset (or the most recent month within the current date slicer selection). This is the "current" figure shown in the headline KPI card on Page 1.

**Used on:** Page 1 — "Latest Month Wait List" KPI card
**Dependencies:** `All_Data[Total]`, `All_Data[Archive_Date]`
**Note:** `MAX(All_Data[Archive_Date])` dynamically finds the latest date in the current filter context, so the measure responds correctly when the date slider is adjusted.

---

### PY Latest Month Wait List

```dax
PY Latest Month Wait List = 
VAR LatestMonth = MAX(All_Data[Archive_Date])
VAR PriorYearMonth = EDATE(LatestMonth, -12)
RETURN
    CALCULATE(
        SUM(All_Data[Total]),
        All_Data[Archive_Date] = PriorYearMonth
    ) + 0
```

**Purpose:** Returns the total wait list count for the same month in the prior year — the direct year-on-year comparison point. Displayed alongside `Latest Month Wait List` in the headline KPI section so management can immediately see whether the wait list has grown or shrunk versus last year.

**Used on:** Page 1 — "PY Latest Month Wait List" KPI card
**Dependencies:** `All_Data[Total]`, `All_Data[Archive_Date]`
**Note:** `EDATE(..., -12)` shifts the latest date back exactly 12 months, matching the same calendar month in the prior year. This avoids issues with varying month lengths that can occur with simple date subtraction.

---

## 3. Toggle Measures — Average vs Median

This section powers the Average / Median toggle button on Page 1. The pattern uses a disconnected table to capture the button selection, then a switch measure to route to the correct calculation.

---

### How the toggle works

A small disconnected table called `Toggle_Selection` was created manually in Power Query with two rows:

| Toggle_Value |
|---|
| Average |
| Median |

This table has **no relationship** to any other table in the model. It feeds the button slicer on Page 1. The `Avg/Median Toggle` measure reads the selected value and returns the appropriate result.

---

### Avg/Median Toggle

```dax
Avg/Med Wait List = 
SWITCH(
    VALUES('Calculation Method'[Calc method]), 
    "Average", [Average Wait List], 
    "Median", [Median Wait List])
```

**Purpose:** The single measure that drives the Key Indicators chart. When the user clicks "Average" on Page 1, `SELECTEDVALUE()` returns "Average" and the measure returns `[Average Wait List]`. When "Median" is selected, it returns `[Median Wait List]`.

**Used on:** Page 1 — Key Indicators (Time Band vs Age Profile) chart
**Dependencies:** `Toggle_Selection[Toggle_Value]`, `Average Wait List`, `Median Wait List`
**Note:** `SELECTEDVALUE()` returns BLANK when multiple values are selected or nothing is selected. The `IF` treats BLANK as falsy, so it defaults to `[Median Wait List]` in that case — you can swap to default to Average by reversing the condition if preferred.

---

## 4. Dynamic / Switch Measures

These measures support the case-type-specific KPI cards and the donut chart on Page 1.

---

### Dynamic Title 

```dax
Dynamic Title =
SWITCH(
    VALUES('Calculation Method'[Calc method]),
    "Average", "Key Indicators - Patient Wait List (Average)",
    "Median",  "Key Indicators - Patient Wait List (Median)"
)
```

**Purpose:** Isolates the latest month total for Inpatient cases only. Used to show the Inpatient slice of the headline KPI independently of the slicer selection.

**Used on:** Case Type donut chart, Inpatient KPI card
**Dependencies:** `Latest Month Wait List`, `All_Data[Case_Type]`

---

## 5. Conditional / Validation Measures

These toggle

---

### No Data Left

```dax
NO Data Left =
IF(
    ISBLANK(CALCULATE(SUM(All_Data[Total]), All_Data[Case_Type] <> "Outpatient")),
    "No Data for Selected Criteria",
    ""
)
```

---

### No Data Right

```dax
NO Data Right = 
IF(
    ISBLANK(CALCULATE(SUM(All_Data[Total]), All_Data[Case_Type]="Outpatient")), 
    "No Data for Selected Criteria", 
    "")
)
```

---

## Measure Dependencies Map

```
All_Data[Total]
│
├── Total Wait List
│
├── Average Wait List ─────────────────────────┐
│                                              ├──► Avg/Med toggle (SWITCH)
├── Median Wait List ──────────────────────────┘         └──► Dynamic Title
│                                                         └──► Key Indicators chart

All_Data[Total]  (direct, no intermediate measure)
        ├── NO Data Left   (Case_Type <> "Outpatient")
        └── NO Data Right  (Case_Type = "Outpatient")
```

---
