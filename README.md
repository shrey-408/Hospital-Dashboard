# Patient Care & Hospital Performance Dashboard

## Business Problem
The primary goal of this project was to analyze healthcare delivery efficiency and patient experience for the month of June 2024. The analysis specifically aims to:
- Identify bottlenecks in patient wait times.
- Evaluate the correlation between wait times and patient satisfaction.
- Monitor admission vs. discharge rates to optimize bed management.
- Understand demographic distributions (age and gender) to better tailor healthcare services.

## Dataset
The analysis utilized a dataset containing clinical and operational records for a healthcare facility.
- **Source:** `Dashboard.xlsx`
- **Total Rows:** 485 unique patient records.
- **Key Columns:** Patient ID, Wait Time, Satisfaction Score, Age Group, Gender, Attendance Status (Admitted/Not Admitted), and Department Referral.

## Approach
1. **Data Cleaning:** Processed raw Excel exports into structured CSV formats, handling null values in satisfaction scores and waittime records.
2. **Metric Aggregation:** Developed Pivot tables to calculate "Average Wait Time" (35.5 min) and "Average Satisfaction Score" (4.71).
3. **Daily Trend Analysis:** Tracked daily fluctuations in patient volume and wait times to identify peak load days.
4. **Demographic Segmentation:** Categorized patients into 10-year age brackets and binary gender groups to observe service utilization patterns.
5. **Outcome Mapping:** Analyzed the "Referral Department" to see which specialties (e.g., General Practice, Orthopedics) drive the most volume.

## Key Findings
* **Efficiency:** The average patient wait time was **35.5 minutes**, with **61%** of patients experiencing a delay.
* **Satisfaction:** The average satisfaction score was **4.71/10**. Significant dips in satisfaction were noted on June 18th (1.67) which coincided with specific operational delays.
* **Demographics:** The highest volume of patients falls within the **70-79 age group** (72 patients), indicating a high need for geriatric-focused care.
* **Gender Balance:** The patient split was nearly equal, with **246 Males** and **239 Females**.
* **Admission Rates:** **48.5%** of all presenting patients were admitted to the hospital, while **51.5%** were treated and discharged.

## Tools Used
* **Microsoft Excel:** For data organization, Pivot Tables, and Dashboard creation.
* **Data Visualization:** Used Area Sparklines to track daily changes and Bar Charts for departmental and demographic comparisons.
* **Python (Pandas):** Utilized for initial data inspection and metadata extraction.
