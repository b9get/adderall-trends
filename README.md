# Medicaid stimulant prescribing, 2018–2025

Did Medicaid stimulant prescriptions (Adderall, methylphenidate and related ADHD drugs) really rise after 2020, or did they just track the number of people enrolled in Medicaid? This project uses eight years of CMS State Drug Utilization Data and two control drug classes, SSRIs and statins, to separate the two.

## Short answer

During the 2020–2023 enrollment expansion, stimulants rose by less than SSRIs and more than statins. Their rise sits inside the range of the controls, which is what you'd expect if enrollment drove it. The real difference shows up afterwards. When states removed people from Medicaid in 2023–2025, the control drugs fell about 20 points from their peak, but stimulants fell only 3 and ended 2025 near their high. The data here can't say why.

## Data

- Source: [CMS State Drug Utilization Data](https://data.medicaid.gov/) (SDUD), one file per year, 2018–2025, about 5M rows each.
- CMS cuts product names to 10 characters (`DEXTROAMPH`, `ESCITALOPR`). Drugs are selected by matching the start of the name against those truncated stems, including brand names and the misspellings that appear in the data (`FLUOXETENE`, `PRAVASATAT`). The patterns are at the top of `adderall_trends.ipynb`.
- SSRIs are sertraline, fluoxetine, escitalopram and citalopram. Statins are every statin in the files.
- National total rows (`State == 'XX'`) are dropped so states aren't counted twice.
- Each class is summed by quarter and indexed to 2019Q4 = 100, so classes with very different volumes can be compared on one chart.

## Results

![Quarterly stimulant prescriptions](figures/quarterly_trend.png)

![Stimulants vs. control drugs](figures/control_comparison.png)

Index values (2019Q4 = 100):

| Quarter | Stimulants | SSRIs | Statins | What it shows |
|---|---|---|---|---|
| 2020Q2 | 84 | 101 | 97 | Stimulants fall, controls don't |
| 2023Q1 | 114 | 123 | 106 | All three peak together; stimulants between the controls |
| 2025Q4 | 111 | 103 | 88 | Controls fall back, stimulants stay up |

**1. The shared peak.** All three classes climb from 2021 and peak in 2023Q1, at the end of the Medicaid continuous-enrollment period (March 2020 – March 2023). Drugs as unrelated as statins and stimulants peaking in the same quarter points to a common cause, and enrollment is the obvious one. Stimulants peaked at 114, between SSRIs (123) and statins (106), so their rise looks no larger than the controls'. The controls also disagree with each other by 17 points, which means there's no single "enrollment effect" number to subtract.

**2. The 2020Q2 drop.** Stimulants fell to 84 while SSRIs and statins barely moved. The timing matches COVID school closures and disrupted in-person care. Stimulants also dip in most third quarters (94 in 2018Q3 and 2019Q3), which fits with children pausing medication over the summer, so school schedules are a plausible driver. The DEA telehealth waiver in March 2020 made remote prescribing easier, so it would push the other way and doesn't explain the drop.

**3. After the unwinding.** From the 2023Q1 peak to 2025Q4, SSRIs fell 20 points and statins 18, but stimulants fell only 3. By 2025 stimulants are above both controls. Stimulant volume held up as people left Medicaid. Possible reasons include growth in adult ADHD diagnoses, the ongoing stimulant shortage changing which products get filled, and which groups were disenrolled. I haven't tested any of these.

## Correction

An earlier version matched full drug names (`ESCITALOPRAM`, `AMPHET`) against the 10-character names. That silently dropped dextroamphetamine, mixed amphetamine salts and several brands (about a third of stimulant volume), plus escitalopram (about a quarter of SSRI volume). It made stimulants look like they outgrew both controls at the 2023 peak (123 vs. 117 and 107). Fixing the filter reversed that finding and made the post-2023 gap larger.

## Limitations

- **Not normalized by enrollment.** Using control drugs stands in for dividing by monthly enrollment. It doesn't replace it. That's the next step.
- **Suppression.** CMS hides any cell under 11 prescriptions. For stimulants that's 346,057 of 831,457 rows (42%). Small states and rarely prescribed products are undercounted, so state-level comparisons would be biased.
- **Base quarter.** Every number depends on 2019Q4 being a normal quarter. Stimulants are seasonal, so a different base would move the stimulant line relative to the controls.
- **Recent data.** CMS revises recent quarters, so 2025 values (including the 2025Q4 jump) may change.
- **Imperfect controls.** SSRIs and statins have their own trends. SSRI use rose during COVID for reasons unrelated to enrollment.

## Next steps

- Divide by monthly Medicaid enrollment from the CMS enrollment reports to get prescriptions per enrollee.
- Split by state to see whether the post-2023 gap comes from a few states.
- Remove seasonality before indexing.

## Reproduce

[Open the notebook in Colab](https://colab.research.google.com/github/b9get/adderall-trends/blob/main/adderall_trends.ipynb) and run all cells, or locally:

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute adderall_trends.ipynb
```

Raw SDUD files aren't in the repo because they're too large (about 500 MB each). The notebook downloads them from download.medicaid.gov into `data/` on first run.
