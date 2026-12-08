# Hospital Data Analysis — Power BI Project

> **By:** Nadeem Akil  
> **Dataset:** Synthea Sample Hospital Dataset (53,346 Visits)

---

## About This Project

I built this 3-page Power BI dashboard to explore **53,346 hospital visits** and **$6.87M in hospital bills** in a simple, visual way:

1. **Hospital Visits:** Which hours are busiest in the Emergency department, which departments get the most visits, and how long is a normal overnight stay?
2. **Patients Coming Back:** How many overnight patients return to the hospital within 30 days after going home?
3. **Bills & Payments:** Out of **$6.87M** billed, why was only **$3.31M (48.2%)** paid, and which groups left the most unpaid?

Instead of loading one big flat file, I connected a main visits table (`Fact_Encounters`) to 4 smaller lookup tables (`Dim_Patients`, `Dim_Payers`, `Dim_Conditions`, `Dim_Date`) and kept all 15 DAX formulas together in `_All_Measures`. In Power Query, I fixed broken long-stay timestamps in `Outpatient` visits, added helper flags (`Is_Inpatient`, `Is_Emergency`, `Is_Overlap`, `Unpaid_Shortfall`), grouped payers into simple categories, and shortened long medical names into plain English.

---

## Dashboard Pages

### 1. Hospital Visits
![Hospital Visits Page](images/page1_hospital_visits.png)

* **Top Cards:** `Total Visits: 53,346` | `Median Bed Stay: 1.0 Day`
* **What I found:**
  * `Emergency` visits (`2,090`) peak around **1:00 PM (214)** and **11:00 PM (188)**.
  * **Wellness (19,106)**, **Ambulatory (18,936)**, and **Outpatient (9,003)** make up most visits, while `Inpatient` bed stays have a **median length of 1.0 Day**.
  * **Data cleaning in Power Query:** Some old `Outpatient` checkup records stayed open for years and skewed the average to ~125 days, so I reset `Outpatient` stays over 24 hours to a normal **15-minute (`0.25 hr`)** visit.

### 2. Patients Coming Back
![Patients Coming Back Page](images/page2_patients_coming_back.png)

* **Top Cards:** `Returned Within 30 Days: 34.4%` | `Total Returns: 591` | `Valid Bed Stays: 1,718` | `Avg Days to Return: 18.6 Days`
* **What I found:**
  * Out of `1,838` raw inpatient rows, `120` were same-day overlapping records (`Is_Overlap = 1`). Excluding those leaves **`1,718` valid stays**, with **`591` returns within 30 days (`34.4%`)**—matching my Python analysis.
  * **513 of the 591** return visits did not have a diagnosis recorded in the raw data.
  * **Data notes:** `Breast Cancer (39)` and `Lung Cancer (Stage 1) (30 of 31)` look high because this sample dataset labels repeat outpatient-style checkups and treatments as `inpatient`. Also, `Heart Failure` shows `1` return (`13.0` days) because Power BI checks returns after **any** prior inpatient stay (that patient had a Breast Cancer visit 13 days earlier), whereas my SQL check only compared Heart Failure to Heart Failure.
  * *(Note: Patient `Age_Group` in `Dim_Patients.csv` is based on current patient age rather than age at the time of each 1912–2020 visit.)*

### 3. Bills & Payments
![Bills & Payments Page](images/page3_bills_and_payments.png)

* **Top Cards:** `Total Billed: $6.87M` | `Money Paid: $3.31M` | `Money Unpaid: $3.56M` | `Paid %: 48.2%`
* **What I found:**
  * **No Insurance (Self-Pay):** `$1,310,431` billed across `10,175` visits with **`$0`** paid (`0.0%`).
  * **Blue Cross Blue Shield:** Lowest paid share among commercial insurers at **`51.2%`** (`$415,073` unpaid).
  * **Urgent Care:** `$306,497` billed across `2,373` visits with **`$0`** paid by insurance.
  * Totals tie out exactly with my Excel and SQL projects (`$6,868,312.95` total billed).

---

## Tables & Relationships

* **Main Table:** `Fact_Encounters` (53,346 visits with timestamps, stay length, billing numbers, and pre-calculated 30-day return flags from the cleaned dataset)
* **Lookup Tables (connected 1-to-many to `Fact_Encounters`):**
  * `Dim_Patients` — patient age groups and demographics
  * `Dim_Payers` — insurance company names and groups (`Commercial`, `Government`, `Uninsured Self-Pay`)
  * `Dim_Conditions` — short plain-English condition names
  * `Dim_Date` — calendar dates

---

## Folder Contents

* `healthcare-powerbi-portfolio.pbip` — Power BI project file
* `healthcare-powerbi-portfolio.Report/` — 3 dashboard pages and visual settings
* `healthcare-powerbi-portfolio.SemanticModel/` — data tables, Power Query steps, relationships, and DAX measures
* `data/` — prepared CSV files loaded by Power Query
* `images/` — screenshots of each dashboard page

## How to Open on Your Computer

1. Download or clone this folder and open `healthcare-powerbi-portfolio.pbip` in **Power BI Desktop**.
2. Go to **Transform Data -> Data source settings** and point the CSV file paths to your local `data/` folder.
3. Click **Refresh** to reload the tables and visuals.
