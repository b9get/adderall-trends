# Medicaid Stimulant Prescribing, 2018-2025

Analysis of ADHD stimulant prescriptions in Medicaid using CMS State Drug
Utilization Data, with attention to the March 2020 telehealth waiver.

## Status
Work in progress. The quarterly trend below is descriptive only.

## Data
CMS State Drug Utilization Data, 2018-2025 (8 annual files, ~5M rows each).
Filtered to amphetamine and methylphenidate products by name pattern.
Raw CSVs are not committed; `notebooks/` re-downloads them from Medicaid.gov.

## Method notes
- National aggregate rows (State == 'XX') dropped to avoid double-counting.
- CMS suppresses cells with fewer than 11 prescriptions. 223,214 of 534,517
  rows are suppressed, so low-volume states are underrepresented.
- 2025 data may be incomplete for recent quarters.

## Known confound
Prescription counts are not adjusted for Medicaid enrollment. Continuous
enrollment (Mar 2020 - Mar 2023) grew the covered population substantially,
and the subsequent unwinding removed roughly 25 million people. The observed
peak at 2023Q1 coincides exactly with this boundary, so the trend may reflect
enrollment rather than prescribing behavior. Not yet disentangled.

![Quarterly trend](figures/quarterly_trend.png)
