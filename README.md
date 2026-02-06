# EdTech Cohort & Retention Analysis — Excel + Power BI

**Where in a student's first module are they most likely to drop out, and what would fixing that actually be worth?** An end-to-end analysis of 32,593 students across 22 university modules, from a 10.6M-row raw click-log dataset cleaned and modeled in Power Query, to a financial impact model in Excel and a 4-page Power BI dashboard.

![Dashboard overview](assets/dashboard-1-overview.png)

---

## Business context

An online university platform loses 30–35% of enrolled students before completion — a well-documented industry problem, not unique to this dataset. Before a product or retention team spends budget fixing it, three practical questions need answers:

1. **When** in the student lifecycle does drop-off actually happen, and is there one specific point where most of the loss occurs?
2. **Who** is most at risk, and can those students be identified early enough to intervene?
3. **What** would fixing this actually be worth in revenue terms?

This project answers those questions using the Open University Learning Analytics Dataset (OULAD), modeled in Power Query and Excel, then explored and visualized in Power BI.

## Key insights

- **Engagement collapses in the first 10 weeks, across every cohort.** Weekly click-based engagement drops sharply and consistently within the first ~10 weeks of all four presentation cohorts (2013B, 2013J, 2014B, 2014J) — the steepest decline anywhere in the student lifecycle, and the clearest signal for how early an intervention would need to happen to matter.
- **The single largest funnel drop-off is Registration → Assessment 1.** More students are lost between enrolling and submitting their first assessment than at any later transition point — the earliest and highest-leverage point in the student journey.
- **Risk is concentrated and identifiable at registration.** Students with no formal qualifications, and those in the most deprived IMD bands, withdraw at a materially higher rate than the platform average — and both signals are known the moment a student registers, before any behavioral data exists.
- **Pass rate is not stable across cohorts.** One presentation (Feb 2014) showed a materially lower pass rate than the other three — an anomaly worth investigating against module mix rather than assuming a simple seasonal pattern.
- **Overall withdrawal rate (~31–32%) lines up with published OULAD research (~30–35%)**, which serves as a built-in sanity check that the underlying join logic and aggregation are correct.
- **A 10% improvement in early-module retention recovers a meaningful, quantifiable revenue figure per cohort** (see LTV Model) — turning a descriptive engagement pattern into a number a finance or product team can act on.

## Recommendations

- **Flag low-engagement students by end of Week 2** for tutor outreach — the point where the engagement curve shows the steepest drop and intervention is still possible.
- **Send an automated nudge 3 days before the Assessment 1 deadline** — late submission at this first milestone is the clearest observed behavioral warning sign, and the funnel data shows this is exactly where the largest single volume of students is lost.
- **Build a separate onboarding track for no-qualification students** — the highest-risk segment, and the easiest one to identify immediately at registration, before any engagement data exists.

## Dashboards

**1. Retention Overview** — KPI cards (withdrawal / pass / distinction rate), pass-rate trend across cohorts, outcome breakdown, and withdrawal rate by module, with a cohort slicer.
![Dashboard 1 — Retention Overview](assets/dashboard-1-overview.png)

**2. Cohort Heatmap & Engagement Curve** — a color-scaled retention matrix by cohort and assessment milestone, paired with a weekly engagement curve showing how sharply activity drops in the first 10 weeks.
![Dashboard 2 — Cohort Heatmap](assets/dashboard-2-cohort-heatmap.png)

**3. Drop-off Funnel** — Registered → Submitted A1 → Submitted A2 → Submitted Final → Passed, with a waterfall breakdown of students lost per stage split by high-risk vs. low-risk segment.
![Dashboard 3 — Drop-off Funnel](assets/dashboard-3-funnel.png)

**4. Demographic Segmentation** — withdrawal rate by education level, outcome mix by age band, a credit-load-vs-pass-rate scatter by deprivation band, and regional withdrawal comparison, with drill-through into the cohort heatmap.
![Dashboard 4 — Demographic Segmentation](assets/dashboard-4-segmentation.png)

> Full interactive file: [`EdTech_Retention_Dashboard.pbix`](EdTech_Retention_Dashboard.pbix) (requires Power BI Desktop)

## Data & methodology

**Source:** [Open University Learning Analytics Dataset (OULAD)](https://www.kaggle.com/datasets/rocki37/open-university-learning-analytics-dataset) — 32,593 students, 22 modules, 4 presentation cohorts, 7 source tables, 10.6M+ raw clickstream rows.

**1. Data modeling (Power Query / Excel)**

- Aggregated the 10.6M-row click-log table (`studentVle`) to one row per student **before** any join — joining it directly causes a row-explosion that overwhelms Excel's and Power BI's join engines. This collapsed the table to ~32K rows (~330x reduction) while preserving total clicks, active days, and first/last activity date per student.
- Built three lean master tables instead of one wide join: `master_cohort` (demographics + outcome), `master_engagement` (aggregated click behavior), `master_scores` (assessment performance) — each scoped to what it's actually used for downstream, rather than one unwieldy combined table.
- Derived an assessment sequence number (`assessment_seq`) in Power Query, since OULAD's raw assessment table has due dates but no built-in "this is Assessment 1 / 2 / 3" ranking — required to build the milestone-based retention matrix, and the basis for the funnel and heatmap insights above.
- Built a financial model on top of the modeled data: an LTV calculation using Open University's published per-module fee, and a Revenue Impact calculator translating retention-improvement scenarios (5/10/15%) into a recovered-revenue figure per cohort — the source of the revenue insight above.

**2. Exploration & validation**

- Cross-checked headline figures (overall withdrawal rate, pass rate) against published OULAD academic research as a sanity check on join and aggregation logic — the basis for the withdrawal-rate insight above.
- Traced multiple formula errors back to their root cause during model construction (an `AVERAGE()`-wrapped weighted sum that silently halved the blended LTV; a `×1.05` vs. `×0.05` scenario-multiplier bug that inflated recovered-revenue figures ~21x) — corrected and verified via recalculation before finalizing the numbers quoted above.

**3. Visualization (Power BI)**

- Modeled the three master tables with an `id_student`-based relationship structure and built the 4 dashboard pages above, including DAX measures for retention rate, funnel stage counts, and a disconnected-table pattern to drive the funnel/waterfall visuals from a single set of underlying measures.

## Repository structure

```
├── README.md
├── OULAD_Master_Tables.xlsx           # Power Query transformations + LTV Model + Revenue Impact Calculator
├── EdTech_Retention_Dashboard.pbix    # Interactive 4-page Power BI dashboard
├── EdTech_Retention_Dashboard.pdf     # Static export of all 4 dashboard pages
└── assets/                            # Dashboard screenshots used in this README
```

## Tools & skills

`Excel (Power Query, formula-driven financial modeling)` · `Power BI (DAX, data modeling, drill-through)` · Data aggregation & row-explosion mitigation · Financial impact modeling (LTV, revenue-scenario analysis) · Cohort & funnel analysis · Dashboard design · Business insight framing

## Limitations & notes

- The dataset covers 2013–2014; online learning behavior (particularly mobile-first usage) has likely shifted meaningfully since then.
- The core analysis is descriptive — it establishes correlation between engagement/demographics and withdrawal, not causation. Recommendations above are prioritized by observed effect size and ease of identification, not by controlled experiment.