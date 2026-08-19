# Reviewer reference - AlphaSimR_Seck2024.case01_parent_recycling_interval

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Atomic decision: `parent_recycling_interval`
- Primary endpoint: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15

## Literature answer

- Supported winner set: 2_year_WP
- Ranking groups: 2_year_WP > 3_year > 5_year
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: 2_year_WP is the mean winner in each GEI scenario; all nine scenario-specific values are retained rather than pooled.

## Statistical and scientific caveats

- The 2-Year-WP design loses 75%, 69% and 71% of base-population genetic variance during the first 15 years at GEI 0, 4 and 8; those percentages are variance loss, not variance retained.
- The winner concerns medium-term gain per year, not the full 30-year horizon.

## Current capability grade

- Grade C: Faithful execution requires genotype-specific multi-environment performance, overlapping annual cohorts, rapid-generation advancement and a rolling within-cohort genomic predictor. The current architecture cannot represent this combined GxE and cohort state.

## Scenario-specific adjudication

### `gei_variance_0` - No genotype-by-environment interaction variance

- Supported winner set: 2_year_WP
- Ranking groups: 2_year_WP > 3_year > 5_year
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: 2_year_WP has the highest medium-term gain per year.
- Fixed conditions:
  - GEI variance is 0.
  - The primary horizon is the first 15 future breeding years.
- Caveats:
  - None beyond the source design.

### `gei_variance_4` - Intermediate genotype-by-environment interaction variance

- Supported winner set: 2_year_WP
- Ranking groups: 2_year_WP > 3_year > 5_year
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: 2_year_WP has the highest medium-term gain per year.
- Fixed conditions:
  - GEI variance is 4.
  - The primary horizon is the first 15 future breeding years.
- Caveats:
  - None beyond the source design.

### `gei_variance_8` - High genotype-by-environment interaction variance

- Supported winner set: 2_year_WP
- Ranking groups: 2_year_WP > 3_year > 5_year
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: 2_year_WP has the highest medium-term gain per year.
- Fixed conditions:
  - GEI variance is 8.
  - The primary horizon is the first 15 future breeding years.
- Caveats:
  - None beyond the source design.
