# AlphaSimR_Seck2024.case02_two_year_prediction_basis_medium_term

- Publication: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Grade: C
- Atomic question: For a two-year parent-recycling program over the first 15 years, does between-cohort or within-cohort genomic prediction maximize gain per year at each GEI variance level?
- Decision variable: `two_year_prediction_basis`
- Candidate/domain: between_cohort_BP, within_cohort_WP
- Primary metric: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15
- Horizon: 30 future breeding years, with the primary comparison calculated over the first 15 years.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The choice requires explicit overlapping cohorts, between-cohort versus within-cohort training/target relationships and genotype-specific GxE records. The current architecture cannot represent those rolling multi-cohort prediction states.
