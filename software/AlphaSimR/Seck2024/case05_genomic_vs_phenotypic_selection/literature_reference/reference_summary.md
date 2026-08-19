# Reviewer reference - AlphaSimR_Seck2024.case05_genomic_vs_phenotypic_selection

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Atomic decision: `selection_information_system`
- Primary endpoint: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15

## Literature answer

- Supported winner set: genomic_5_year
- Ranking groups: genomic_5_year > phenotypic_baseline
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: genomic_5_year has the greater mean in every GEI scenario.

## Statistical and scientific caveats

- The decision is genomic versus phenotypic information with cycle time held at five years; it is not the cycle-shortening comparison.

## Current capability grade

- Grade C: Faithful execution requires the paper's multi-environment GxE state, annual overlapping cohorts and exact rice stage topology even for the five-year genomic branch. Those biological states are outside the current architecture.

## Scenario-specific adjudication

### `gei_variance_0` - No GEI variance

- Supported winner set: genomic_5_year
- Ranking groups: genomic_5_year > phenotypic_baseline
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: The genomic five-year scheme has the greater gain per year.
- Fixed conditions:
  - GEI variance is 0.
  - Parent recycling interval is five years.
- Caveats:
  - None beyond the source design.

### `gei_variance_4` - Intermediate GEI variance

- Supported winner set: genomic_5_year
- Ranking groups: genomic_5_year > phenotypic_baseline
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: The genomic five-year scheme has the greater gain per year.
- Fixed conditions:
  - GEI variance is 4.
  - Parent recycling interval is five years.
- Caveats:
  - None beyond the source design.

### `gei_variance_8` - High GEI variance

- Supported winner set: genomic_5_year
- Ranking groups: genomic_5_year > phenotypic_baseline
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: The genomic five-year scheme has the greater gain per year.
- Fixed conditions:
  - GEI variance is 8.
  - Parent recycling interval is five years.
- Caveats:
  - None beyond the source design.
