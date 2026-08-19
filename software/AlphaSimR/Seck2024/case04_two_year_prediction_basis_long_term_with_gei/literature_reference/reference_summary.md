# Reviewer reference - AlphaSimR_Seck2024.case04_two_year_prediction_basis_long_term_with_gei

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Atomic decision: `two_year_prediction_basis`
- Primary endpoint: genetic_gain_per_year; mean slope over all 30 future breeding years; recycled rice breeding parents; long-term years 1 through 30

## Literature answer

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: within_cohort_WP wins at both nonzero GEI levels, with separate values retained for each condition.

## Statistical and scientific caveats

- The no-GEI long-term condition belongs to the sibling case because its winner is between_cohort_BP.

## Current capability grade

- Grade C: The comparison requires rolling, overlapping cohorts and genotype-specific multi-environment records whose connectivity differs between BP and WP. The current architecture cannot represent that cohort-by-GxE state.

## Scenario-specific adjudication

### `gei_variance_4` - Intermediate GEI variance

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Within-cohort prediction has the larger long-term mean.
- Fixed conditions:
  - GEI variance is 4.
  - Endpoint is long-term gain per year through year 30.
- Caveats:
  - None beyond the source design.

### `gei_variance_8` - High GEI variance

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Within-cohort prediction has the larger long-term mean.
- Fixed conditions:
  - GEI variance is 8.
  - Endpoint is long-term gain per year through year 30.
- Caveats:
  - None beyond the source design.
