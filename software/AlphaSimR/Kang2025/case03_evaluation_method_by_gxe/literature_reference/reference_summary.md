# Reviewer reference - AlphaSimR_Kang2025.case03_evaluation_method_by_gxe

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Genomic selection strategies to overcome genotype by environment interactions in biosecurity-based aquaculture breeding programs
- DOI: 10.1186/s12711-025-00949-3
- Atomic decision: `breeding_value_evaluation_method`
- Primary endpoint: cumulative_genetic_gain_bodyweight_CE; mean across 10 replicates; nucleus population evaluated for commercial-environment breeding value; generation G30 relative to G0

## Literature answer

- Supported winner set: ssGBLUP
- Ranking groups: ssGBLUP > PBLUP
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: ssGBLUP is the supported winner at all three GxE levels.

## Statistical and scientific caveats

- The ssGBLUP candidate includes its necessary selective-genotyping configuration; this is a complete evaluation-method comparison, not an isolated algorithm toggle.

## Current capability grade

- Grade C: Faithful execution requires sexed aquatic animals in full-sib families, a biosecurity-preserving TG/SG split, two genetically correlated environments, selective genotyping feeding ssGBLUP, and optimum-contribution mating. The current architecture cannot represent this joint population and information-flow state.

## Scenario-specific adjudication

### `corr_0p2` - initial NE-CE genetic correlation 0.2

- Supported winner set: ssGBLUP
- Ranking groups: ssGBLUP > PBLUP
- Answer status: REPORTED_EXACT
- Interpretation: ssGBLUP wins: 74.86±3.18 versus PBLUP 45.36±1.99.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.2.
- Caveats:
  - None beyond the source design.

### `corr_0p5` - initial NE-CE genetic correlation 0.5

- Supported winner set: ssGBLUP
- Ranking groups: ssGBLUP > PBLUP
- Answer status: REPORTED_EXACT
- Interpretation: ssGBLUP wins: 80.82±2.30 versus PBLUP 57.16±1.98.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.5.
- Caveats:
  - None beyond the source design.

### `corr_0p8` - initial NE-CE genetic correlation 0.8

- Supported winner set: ssGBLUP
- Ranking groups: ssGBLUP > PBLUP
- Answer status: REPORTED_EXACT
- Interpretation: ssGBLUP wins: 83.52±3.81 versus PBLUP 68.45±2.74.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.8.
- Caveats:
  - None beyond the source design.
