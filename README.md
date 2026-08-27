# Mortality Data Cleaning & Excess Deaths Analysis
This project analyzes weekly mortality data and constructs a baseline to compute excess deaths. The dataset required extensive cleaning due to suppressed values, 
structural inconsistencies, missing weeks, and metadata fields that did not describe the analytical unit. 
The final cleaned dataset supports reliable week‑level and jurisdiction‑level analysis.
# Dataset Description
Each row is intended to represent a unique combination of:
Jurisdiction (State)
Week
Year
Age Group
Number of Deaths
However, the raw dataset includes suppressed values, metadata columns, and incomplete weeks that must be addressed before analysis.
# Key Data Issues Identified
1. Suppressed Low Counts
Weekly death counts between 1 and 10 are not published.
Suppressed rows appear as blank values with a suppression note.
Therefore, the smallest published value is 11, which is not a true minimum.
These missing values represent unknown counts, not zeros.
2. Metadata Columns
Columns such as State_Abbreviation, Time_Period, Type, Suppress, and Note do not describe the analytical unit.
After filtering to a single Type (e.g., “Unweighted”), the column becomes constant and is removed.
3. Structural Problems
Week 53 appears only in some years, so it was removed.
Non‑state jurisdictions included - filtered to the 50 U.S. states.
# Cleaning Steps Performed
Removed metadata columns.
Dropped suppressed rows (Number_of_Deaths = NaN).
Removed Week 53.
Filtered to valid U.S. states.
Checked and removed duplicates.
Constructed a baseline using 2015–2019 average deaths grouped by:
Jurisdiction
Week
Age Group
Filled missing baseline values using:
Forward‑fill
Backward‑fill
Week‑specific fallback averages
Created an Excess_Deaths column:
Excess_Deaths = Number_of_Deaths - Avg_Deaths
# Visualizations
The project includes:
Weekly total deaths by year
Excess deaths by week for 2020
Diagnostics showing missing late‑2021 data causing artificial drops
# Key Decisions
NaNs were not imputed because they represent suppressed values, not zeros.
Baseline gaps were filled using ffill/bfill and week‑specific fallback to preserve seasonality.
Suppressed rows were removed to avoid bias.
Metadata fields were dropped once they no longer provided information.
Duplicate rows were detected and removed.
Late 2021 data is incomplete (Weeks 40–44 are missing for several states).

Note: This project was built as part of a learning journey and is intended for demonstration only.
