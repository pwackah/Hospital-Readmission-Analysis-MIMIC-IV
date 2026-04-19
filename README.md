# Hospital Readmission Analysis: Identifying High-Risk Drivers of 30-Day Readmissions
### Author: Prosper Wiredu Ackah
### Tools Used: Cloud Computing (GCP), SQL (BigQuery), Tableau
### Domain Knowledge: Healthcare Data Analytics, Clinical Quality, Hospital Operations, Readmissions, Population Health
### Data Source: [MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) (Medical Information Mart for Intensive Care)

---

## 1. The Clinical & Business Challenge (Ask)
The primary objective of this project is to identify clinical, demographic, and utilization factors most strongly associated with **30-day hospital readmissions**. Readmissions are critical indicators of healthcare quality; high rates often signal gaps in discharge planning, chronic disease management, or post-acute follow-up.

**Core Analytical Questions:**
* What is the baseline 30-day readmission rate across the study population?
* Which specific clinical conditions present the highest risk of return to care?
* How do demographic factors (race, gender) and utilization metrics (Length of Stay) correlate with readmission probability?
* How can these insights be synthesized into a decision-support tool for hospital administrators?

---

## 2. Data Sources & Scope (Prepare)
The analysis utilized structured relational data from the **Hosp** and **Core** modules of MIMIC-IV.

* **Population Size:** 546,028 total admissions.
* **Key Metrics:** Total Admissions, Average Length of Stay (LOS), and 30-Day Readmission Rate.
* **Data Structure:** Integrated the `admissions`, `patients`, and `diagnoses_icd` tables to map ICD codes to human-readable condition titles.
* **Feature Engineering:** Raw data was transformed into analytical groups, including **Condition Groups** (e.g., Kidney/Renal Disease, Diabetes/Endocrine) and **Standardized Race Groups** to reduce categorical noise.

---

## 3. Data Engineering & Processing (Process)
A significant technical focus was placed on maintaining data integrity during the ETL process in BigQuery.

* **Handling One-to-Many Joins:** Joining admissions to diagnoses initially inflated row counts because one admission (hadm_id) typically has multiple associated diagnosis codes.
* **Validation Logic:** SQL validation queries ensured that **Total Admissions** remained distinct at the `hadm_id` level, preventing metrics like Average LOS from being artificially skewed by diagnosis expansion.
* **Normalization:** Race labels were standardized using Title Case formatting in SQL, and complex ICD families were consolidated into high-level categories to improve dashboard scannability.

---

## 4. Technical Logic & Statistical Trends (Analyze)
The analysis identified a clear hierarchy of risk based on the primary diagnosis:

| Condition Group | Readmission Rate |
| :--- | :--- |
| **Kidney / Renal Disease** | **24.8%** |
| **Anemia / Blood Disorders** | **23.2%** |
| **Diabetes / Endocrine** | **22.1%** |
| **Infection / Sepsis** | **21.9%** |
| **Gastrointestinal** | **21.6%** |
| **Heart / Cardiac Disease** | **20.8%** |
| **Respiratory / Pulmonary** | **20.6%** |

**Utilization & Demographic Variance:**
* **Length of Stay (LOS) Impact:** A direct correlation was observed; as LOS increases, the readmission rate trends upward, peaking for patients with extended hospitalizations.
* **Gender Disparity:** Male patients exhibited a higher readmission rate (**21.8%**) compared to female patients (**18.7%**).
* **Demographic Trends:** Readmission rates fluctuated across race groups, with the **American Indian / Alaska Native** and **Black / African American** group showing the highest relative rate at **22.8%** and **22.2** respectively.

---

## 5. Visualization & Dashboard Design (Share)
The final Tableau dashboard was structured through four distinct layers:

* **KPI Row:** Highlights the overall 30-day readmission rate of **20.2%**, an average LOS of **4.7 days**, and the total volume of **546,028 admissions**.
* **Primary Insight focal point:** A large horizontal bar chart ranks the **Top 5 Condition Groups** by readmission rate to identify which clinical lines require intensive resources.
* **Secondary Segmentation:** Charts including **Readmission Rate by Race**, **Gender**, and the **LOS vs. Readmission** line chart surface hidden disparities and trends.
* **Insights & Recommendations Panel:** A narrative panel translates visual patterns into clinical interpretation for quality improvement meetings.

---

## 6. Strategic Recommendations (Act)
Based on data-driven insights, the following operational interventions are recommended:
* **Prioritize High-Risk Condition Groups:** Care management resources and specialized clinical management programs should be prioritized for patients with **Kidney/Renal Disease**, **Anemia**, and **Diabetes**.
* **Target Long-Stay Patients for Intervention:** Patients exceeding the **4.7-day average LOS** should be automatically flagged for enhanced discharge planning, medication reconciliation, and 48-hour post-discharge follow-up calls. The dashboard shows that risk continues to climb as LOS increases, peaking significantly around the 70-80 day range.
* **Strengthen Transitional Care Strategies:** Hospitals should reinforce post-discharge support, including patient education and outpatient navigation, particularly for the demographic groups identified as having higher readmission rates (e.g., Male patients and those in the American Indian and Alaska Native category).
* **Standardize Reporting Logic:** Adopt the **"Grouped Condition Logic"** for all future regional quality scorecards to ensure clinical trends are not masked by the extreme granularity of raw ICD-10 coding.
* **Monitor Health Equity:** Investigate the underlying drivers (e.g., access to care or social determinants) behind the observed **Race** and **Gender disparities** to ensure equitable distribution of discharge resources.
---

## 7. Limitations & Caveats
To maintain analytical integrity, several constraints regarding the dataset must be acknowledged:
* **Proxy Outcome:**  30-day readmission is an important but imperfect quality indicator; not all readmissions are avoidable, and some may reflect appropriate clinical returns to care.
* **Diagnosis Expansion Complexity:**  While controlled via distinct counts, a single admission often involves multiple comorbidities. Risk is frequently cumulative across these conditions rather than tied to a single "Condition Group".
* **Descriptive vs. Causal:**  Demographic differences (Race/Gender) and utilization trends are descriptive; further multivariable analysis is required to evaluate causality.
* **Retrospective Nature:**  The dataset (2008–2022) reflects historical patterns and does not capture real-time changes in outpatient care quality or specific post-discharge social determinants of health (SDOH).
* **Grouping Bias:**  While grouping improves clarity, it can mask meaningful heterogeneity within specific subgroups or rarer clinical conditions.


---
To complete the final section of your **README.md** before moving on to the next task, add the following "External Resources" section. This will provide visitors with direct links to your in-depth documentation and the live interactive visualization, just like in your TCGA repository.

---

## 📄 Detailed Technical Report

For a deep dive into the clinical methodology, SQL data engineering logic, and expanded prognostic findings of this study, please refer to the [Full Technical Case Study (PDF)](https://www.google.com/search?q=./Docs/Hospital_Readmission_Technical_Report.pdf).

## 📊 Interactive Dashboard

The live version of this analysis, including dynamic clinical and demographic filters, can be accessed via Tableau Public:
[**Interactive Readmission Analysis Dashboard**](https://www.google.com/search?q=https://public.tableau.com/app/profile/prosper.ackah/viz/HospitalReadmissionAnalysis_1713550000/Dashboard1)

---

## ⚖️ License & Data Attribution

  * **License:** This project is licensed under the **MIT License**.
  * [cite_start]**Data Source:** [MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/). [cite: 76] [cite_start]Consistent with the PhysioNet Data Use Agreement, no raw patient data is hosted in this repository; only processed analytical logic and aggregated visualizations are provided. [cite: 121, 125]

---

## License & Data Attribution
* **License:** This project is licensed under the **MIT License**.
* **Data Source:** [MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/). No raw patient data is hosted in this repository in compliance with the PhysioNet Data Use Agreement.
