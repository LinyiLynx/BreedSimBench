# Reviewer reference - AlphaSimR_Kang2025.case02_sg_count_by_gxe

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Genomic selection strategies to overcome genotype by environment interactions in biosecurity-based aquaculture breeding programs
- DOI: 10.1186/s12711-025-00949-3
- Atomic decision: `sg_genotyped_count_per_family`
- Primary endpoint: cumulative_genetic_gain_bodyweight_CE; mean across 10 replicates; nucleus population evaluated for commercial-environment breeding value; generation G30 relative to G0

## Literature answer

- Supported winner set: 80
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The raw tested-count winner is 80 in all scenarios; this is deliberately separated from the author's cost-aware 50-or-20 recommendation.

## Statistical and scientific caveats

- Winner means the raw Table 2 genetic-gain maximum, not a cost-adjusted utility maximum.
- More SG genotyping increases selection intensity and inbreeding.

## Current capability grade

- Grade C: Faithful execution requires sexed aquatic animals in full-sib families, a biosecurity-preserving TG/SG split, two genetically correlated environments, selective genotyping feeding ssGBLUP, and optimum-contribution mating. The current architecture cannot represent this joint population and information-flow state.

## Scenario-specific adjudication

### `corr_0p2` - initial NE-CE genetic correlation 0.2

- Supported winner set: 80
- Answer status: REPORTED_EXACT
- Interpretation: The raw maximum is 80 SG genotypes: 79.70±2.79.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.2.
- Caveats:
  - The authors state that more than 50 did not significantly improve gain in this strong-GxE setting; 50 is the cost-aware recommendation.

### `corr_0p5` - initial NE-CE genetic correlation 0.5

- Supported winner set: 80
- Answer status: REPORTED_EXACT
- Interpretation: The raw maximum is 80 SG genotypes: 82.96±2.45.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.5.
- Caveats:
  - The operational recommendation remains 50 because the 50-to-80 increment has diminishing value.

### `corr_0p8` - initial NE-CE genetic correlation 0.8

- Supported winner set: 80
- Answer status: REPORTED_EXACT
- Interpretation: The raw maximum is 80 SG genotypes: 83.86±2.81, only 0.34 above 50.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.8.
- Caveats:
  - The paper does not report a cell-specific significant 50-versus-80 difference; 20 already recovers 93.2% of NBS gain when GxE is low.
