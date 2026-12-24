# Medicaid stimulant prescribing, 2018–2025

Did Medicaid stimulant prescriptions (Adderall, methylphenidate and related ADHD drugs) really rise after 2020, or did they just track the number of people enrolled in Medicaid? This project uses eight years of CMS State Drug Utilization Data and two control drug classes, SSRIs and statins, to separate the two.

## Short answer

Most of the 2020–2023 rise is shared with the control drugs, so most of it looks like enrollment, not a change in prescribing. Not all of it: stimulants rose a few points more than the controls at the peak, and they stayed elevated after enrollment fell while the controls dropped. The data here can't say why.

## Data

- Source: [CMS State Drug Utilization Data](https://data.medicaid.gov/) (SDUD), one file per year, 2018–2025, about 5M rows each.
- Drugs selected by truncated product-name stems (list in `<FILE WITH THE STEM LIST>`).
- National total rows (`State == 'XX'`) dropped so states aren't double counted.
- Each class is summed by quarter and indexed to 2019Q4 = 100, so classes with very different volumes can be compared on one chart.

## Results

![Quarterly stimulant prescriptions](figures/quarterly_trend.png)

![Stimulants vs. control drugs](figures/control_comparison.png)

Index values read from the chart above (2019Q4 = 100):

| Quarter | Stimulants | SSRIs | Statins | What it shows |
|---|---|---|---|---|
| 2020Q2 | 81 | 100 | 97 | Stimulants fall, controls don't |
| 2023Q1 | 123 | 117 | 107 | All three peak together |
| 2025Q4 | 108 | 97 | 90 | Stimulants stay up, controls fall |

**1. The shared peak.** All three classes climb from 2021 and peak in 2023Q1, at the end of the Medicaid continuous-enrollment period (March 2020 – March 2023), then fall during the unwinding. Drugs as unrelated as statins and stimulants moving together points to a common cause, and enrollment is the obvious one. Stimulants still peaked about 5 points above SSRIs and 16 above statins, so enrollment doesn't account for all of it.

**2. The 2020Q2 drop.** Stimulants fell to 81 while SSRIs and statins barely moved. The timing matches COVID school closures and disrupted in-person care. Stimulants also dip in most third quarters (2018Q3, 2019Q3), which is consistent with children pausing medication over the summer, so school schedules are a plausible driver. The DEA telehealth waiver in March 2020 loosened remote prescribing, so it would push the other way and doesn't explain the drop.

**3. After the unwinding.** From 2024 on, stimulants stayed between 100 and 109 while statins fell to about 90 and SSRIs to about 97. Stimulant volume held up as people left Medicaid. Possible reasons include the ongoing ADHD medication shortage changing what gets filled, growth in adult ADHD diagnoses, and which groups were disenrolled. I haven't tested any of these.

## Limitations

- **Not normalized by enrollment.** Using control drugs stands in for dividing by monthly enrollment. It doesn't replace it. That's the next step.
- **Suppression.** CMS hides any cell under 11 prescriptions: 223,214 of 534,517 filtered rows (42%). Small states and rarely prescribed drugs are undercounted, so state-level comparisons would be biased.
- **Base quarter.** Every number depends on 2019Q4 being a normal quarter. Stimulants are seasonal, so a different base would move the stimulant line relative to the controls.
- **Recent data.** CMS revises recent quarters, so 2025 values may change.
- **Two controls.** SSRIs and statins have their own trends (SSRI use rose during COVID). They are imperfect controls.

## Next steps

- Divide by monthly Medicaid enrollment from the CMS enrollment reports to get prescriptions per enrollee.
- Split by state to see whether the post-2024 gap comes from a few states.
- Remove seasonality before indexing.

## Reproduce

```
pip install -r requirements.txt
<COMMAND THAT RUNS YOUR SCRIPT OR NOTEBOOK>
```

Raw SDUD files aren't in the repo because they're too large. Download them from data.medicaid.gov into `data/`.
