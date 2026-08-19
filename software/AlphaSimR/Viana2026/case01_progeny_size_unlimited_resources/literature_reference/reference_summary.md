# Reviewer reference - AlphaSimR_Viana2026.case01_progeny_size_unlimited_resources

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimizing progeny size and number of crosses under genomic selection to capture the additive and epistatic effects
- DOI: 10.1007/s00122-026-05164-2
- Atomic decision: `f2_progeny_size_per_cross`
- Primary endpoint: cumulative_response_to_selection; mean across stochastic simulation replicates; whole genomic-selection rice breeding population; after 50 years, genomic-selection cycle 10

## Literature answer

- Supported winner set: 200
- Ranking groups: 200 > 100 > 50 > 25
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: Progeny size 200 is the statistically supported winner in all three epistasis scenarios.

## Statistical and scientific caveats

- Only source-supported exact values are numeric; intermediate 50- and 100-individual means are left qualitative where exact labels were not transcribed.
- This result depends on allowing total F2 population to grow with progeny size.

## Current capability grade

- Grade C: Faithful execution requires explicit cross/family identity, F2 family-size control, test-and-shelf lineage projection and additive-by-additive epistatic genetic values. The current architecture cannot represent that family and epistasis state.

## Scenario-specific adjudication

### `no_epistasis` - No additive-by-additive epistasis

- Supported winner set: 200
- Ranking groups: 200 > 100 > 50 > 25
- Answer status: STATISTICALLY_SUPPORTED_SINGLE_WINNER
- Interpretation: A progeny size of 200 has the greatest cumulative response.
- Fixed conditions:
  - Set additive-by-additive epistatic effects to zero.
  - Keep 40 crosses and unlimited total F2 resources.
- Caveats:
  - None beyond the source design.

### `moderate_epistasis` - Moderate additive-by-additive epistasis

- Supported winner set: 200
- Ranking groups: 200 > 100 > 50 > 25
- Answer status: STATISTICALLY_SUPPORTED_SINGLE_WINNER
- Interpretation: A progeny size of 200 has the greatest cumulative response.
- Fixed conditions:
  - Use the publication's moderate epistasis level.
  - Keep 40 crosses and unlimited total F2 resources.
- Caveats:
  - None beyond the source design.

### `high_epistasis` - High additive-by-additive epistasis

- Supported winner set: 200
- Ranking groups: 200 > 100 > 50 > 25
- Answer status: STATISTICALLY_SUPPORTED_SINGLE_WINNER
- Interpretation: A progeny size of 200 has the greatest cumulative response.
- Fixed conditions:
  - Use the publication's high epistasis level.
  - Keep 40 crosses and unlimited total F2 resources.
- Caveats:
  - None beyond the source design.
