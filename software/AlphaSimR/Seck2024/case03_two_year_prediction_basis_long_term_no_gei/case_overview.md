# AlphaSimR_Seck2024.case03_two_year_prediction_basis_long_term_no_gei

- Publication: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Grade: C
- Atomic question: In the absence of GEI, does between-cohort or within-cohort prediction maximize gain per year for a two-year recycling program over the full 30-year horizon?
- Decision variable: `two_year_prediction_basis`
- Candidate/domain: between_cohort_BP, within_cohort_WP
- Primary metric: genetic_gain_per_year; mean slope over all 30 future breeding years; recycled rice breeding parents; long-term years 1 through 30
- Horizon: 30 future breeding years.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution still requires overlapping annual cohorts and within- versus between-cohort genomic prediction states even without GEI. Those rolling cohort relationships are not representable by the current architecture.
