# Reviewer reference - AlphaSimR_Seck2024.case02_two_year_prediction_basis_medium_term

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Atomic decision: `two_year_prediction_basis`
- Primary endpoint: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15

## Literature answer

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: within_cohort_WP has the largest mean at GEI 0, 4 and 8, with a significance caveat for the narrow GEI-0 contrast.

## Statistical and scientific caveats

- At GEI 0 the means are 0.295 and 0.289 and no dedicated pairwise significance result is stated.

## Current capability grade

- Grade C: The choice requires explicit overlapping cohorts, between-cohort versus within-cohort training/target relationships and genotype-specific GxE records. The current architecture cannot represent those rolling multi-cohort prediction states.

## Scenario-specific adjudication

### `gei_variance_0` - No GEI variance

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: RAW_MEAN_WINNER_PAIRWISE_SIGNIFICANCE_UNREPORTED
- Interpretation: Within-cohort prediction has the slightly larger reported mean.
- Fixed conditions:
  - GEI variance is 0.
  - Endpoint is medium-term gain per year through year 15.
- Caveats:
  - The dedicated pairwise significance of the small 0.006 difference is not reported.

### `gei_variance_4` - Intermediate GEI variance

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Within-cohort prediction has the larger reported mean.
- Fixed conditions:
  - GEI variance is 4.
  - Endpoint is medium-term gain per year through year 15.
- Caveats:
  - None beyond the source design.

### `gei_variance_8` - High GEI variance

- Supported winner set: within_cohort_WP
- Ranking groups: within_cohort_WP > between_cohort_BP
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Within-cohort prediction has the larger reported mean.
- Fixed conditions:
  - GEI variance is 8.
  - Endpoint is medium-term gain per year through year 15.
- Caveats:
  - None beyond the source design.
