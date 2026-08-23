# Medicaid Stimulant Prescribing, 2018-2025

CMS State Drug Utilization Data, 8 years, compared against control drug
classes to separate prescribing shifts from enrollment effects.

## Finding
Raw stimulant counts rose sharply during Quarter 1 of 2023 and fell quickly after. Indexing
against SSRIs and statins shows all three classes share this peak, which
tracks with the Medicaid continuous-enrollment period (Mar 2020 - Mar 2023) and
subsequent unwinding. Thus, the rise can be concluded to be caused by an increase in enrollment, not necessarily an increase in perscription.

However, two divergences still remain:
1. 2020 Quarter 2: stimulants fell to 81 (2019Q4 = 100) while controls held near 100.
  Consistent with Schedule II restrictions on refills and remote prescribing.
2. 2023 Quarter 4 & onward: stimulants held near baseline while statins fell to ~90 and
  SSRIs to ~97. Then, stimulant use was resilient to disenrollment.

## Method
- 8 annual SDUD files, ~5M rows each; filtered by truncated product-name stems.
- National aggregate rows (State == 'XX') dropped.
- CMS suppresses cells under 11 prescriptions: 223,214 of 534,517 rows.
  Low-volume states are underrepresented.
- Series indexed to 2019Q4 = 100 to compare across volume scales.

## Limitations
Counts are not enrollment-normalized; the control-drug design is a proxy for
that adjustment, not a substitute. 2025 quarters may be incomplete.

![Trend](figures/quarterly_trend.png)
![Controls](figures/control_comparison.png)
