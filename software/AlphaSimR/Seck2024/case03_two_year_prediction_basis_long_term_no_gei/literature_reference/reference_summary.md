# Reviewer reference - AlphaSimR_Seck2024.case03_two_year_prediction_basis_long_term_no_gei

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Atomic decision: `two_year_prediction_basis`
- Primary endpoint: genetic_gain_per_year; mean slope over all 30 future breeding years; recycled rice breeding parents; long-term years 1 through 30

## Literature answer

- Supported winner set: between_cohort_BP
- Ranking groups: between_cohort_BP > within_cohort_WP
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: between_cohort_BP is the long-term no-GEI winner, 0.233 versus 0.186.

## Statistical and scientific caveats

- This answer is specific to the full 30-year horizon and GEI variance 0; it must not be pooled with the GEI 4 and 8 conditions.

## Current capability grade

- Grade C: Faithful execution still requires overlapping annual cohorts and within- versus between-cohort genomic prediction states even without GEI. Those rolling cohort relationships are not representable by the current architecture.
