# AlphaSimR_Seck2024.case04_two_year_prediction_basis_long_term_with_gei

- Publication: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Grade: C
- Atomic question: When GEI is present, does between-cohort or within-cohort prediction maximize gain per year for a two-year recycling program over the full 30-year horizon?
- Decision variable: `two_year_prediction_basis`
- Candidate/domain: between_cohort_BP, within_cohort_WP
- Primary metric: genetic_gain_per_year; mean slope over all 30 future breeding years; recycled rice breeding parents; long-term years 1 through 30
- Horizon: 30 future breeding years.
- Evaluation scenarios: 2

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The comparison requires rolling, overlapping cohorts and genotype-specific multi-environment records whose connectivity differs between BP and WP. The current architecture cannot represent that cohort-by-GxE state.
