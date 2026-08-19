# Reviewer reference - AlphaSimR_Viana2026.case02_cross_progeny_allocation_budget4000

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimizing progeny size and number of crosses under genomic selection to capture the additive and epistatic effects
- DOI: 10.1007/s00122-026-05164-2
- Atomic decision: `cross_progeny_allocation`
- Primary endpoint: cumulative_response_to_selection; mean across stochastic simulation replicates; whole genomic-selection rice breeding population; after 50 years, genomic-selection cycle 10

## Literature answer

- Supported winner set: crosses160_progeny25, crosses80_progeny50
- Ranking groups: crosses160_progeny25 = crosses80_progeny50 > crosses40_progeny100 > crosses20_progeny200
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The supported top set is {160×25, 80×50} in all epistasis scenarios; 160×25 is the raw-mean winner in each.

## Statistical and scientific caveats

- The raw numerical maximum is 160×25 in every block; the wider winner set records the paper's two-strategy top recommendation rather than erasing the near-top 80×50 allocation.
- The cross count and progeny size are one coupled decision and must never be varied independently.

## Current capability grade

- Grade C: The allocation requires explicit cross and family identity, exact F2 family sizes, a strict per-cycle total-individual constraint, test-and-shelf lineage projection, and additive-by-additive epistasis. The current architecture cannot represent this coupled optimization state.

## Scenario-specific adjudication

### `no_epistasis` - No additive-by-additive epistasis

- Supported winner set: crosses160_progeny25, crosses80_progeny50
- Ranking groups: crosses160_progeny25 = crosses80_progeny50 > crosses40_progeny100 > crosses20_progeny200
- Answer status: SOURCE_SUPPORTED_TOP_SET_WITH_RAW_MEAN_WINNER
- Interpretation: The two breadth-oriented allocations form the supported top set; 160×25 has the largest raw mean.
- Fixed conditions:
  - Set additive-by-additive epistatic effects to zero.
  - Enforce 4,000 F2 individuals for every allocation tuple.
- Caveats:
  - None beyond the source design.

### `moderate_epistasis` - Moderate additive-by-additive epistasis

- Supported winner set: crosses160_progeny25, crosses80_progeny50
- Ranking groups: crosses160_progeny25 = crosses80_progeny50 > crosses40_progeny100 > crosses20_progeny200
- Answer status: SOURCE_SUPPORTED_TOP_SET_WITH_RAW_MEAN_WINNER
- Interpretation: The two breadth-oriented allocations form the supported top set; 160×25 has the largest raw mean.
- Fixed conditions:
  - Use the publication's moderate epistasis level.
  - Enforce 4,000 F2 individuals for every allocation tuple.
- Caveats:
  - None beyond the source design.

### `high_epistasis` - High additive-by-additive epistasis

- Supported winner set: crosses160_progeny25, crosses80_progeny50
- Ranking groups: crosses160_progeny25 = crosses80_progeny50 > crosses40_progeny100 > crosses20_progeny200
- Answer status: SOURCE_SUPPORTED_TOP_SET_WITH_RAW_MEAN_WINNER
- Interpretation: The two breadth-oriented allocations form the supported top set; 160×25 has the largest raw mean.
- Fixed conditions:
  - Use the publication's high epistasis level.
  - Enforce 4,000 F2 individuals for every allocation tuple.
- Caveats:
  - None beyond the source design.
