# Clinical Trial Attrition Analysis

## Project Overview
This project analyzes interventional Phase II, Phase II/III, and Phase III clinical trials that started on or after January 1, 2010. The goal is to study trial duration, status, early stops, participant dropout, and therapeutic areas.

## Dataset
- 10,256 clinical trials
- Data collected from ClinicalTrials.gov
- Participant-flow and dropout data available for 2,417 trials
- Therapeutic-area mapping coverage: 85.2%

## Key Findings
- 2,128 trials were active.
- 6,035 trials were closed; 1,447 were terminated, withdrawn, or suspended.
- Early-stop rate: 24.0%.
- Mean completed-trial enrollment duration: 878.3 days; median: 698 days.
- Mean dropout was 26.42% in Phase II and 24.12% in Phase III.
- The difference in phase-level dropout was not statistically significant (Welch’s t-test, p = 0.094).

## Tools and Outputs
- Python and pandas for data extraction, cleaning, and analysis
- SQLite with 9 SQL queries and result exports
- Excel workbook: `excel/clinical_trial_findings.xlsx`
- Power BI dashboard: `clinical_trial_dashboard.pbix`

## Limitations
- Therapeutic areas are assigned using keyword rules; 14.8% of trials remain classified as Other.
- Dropout analysis includes only trials with usable participant-flow data.
- The results describe observed patterns and do not establish cause and effect.
