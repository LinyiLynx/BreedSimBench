# Reviewer reference - AlphaSimR_Kang2025.case01_tg_strategy_by_gxe

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Genomic selection strategies to overcome genotype by environment interactions in biosecurity-based aquaculture breeding programs
- DOI: 10.1186/s12711-025-00949-3
- Atomic decision: `tg_selective_genotyping_strategy`
- Primary endpoint: cumulative_genetic_gain_bodyweight_CE; mean across 10 replicates; nucleus population evaluated for commercial-environment breeding value; generation G30 relative to G0

## Literature answer

- Supported winner set: T&B
- Ranking groups: T&B > TOP = RAN
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: T&B is the supported winner in all three GxE scenarios.

## Statistical and scientific caveats

- Ranking groups use the across-design Tukey test, while numeric rows are scenario-specific Table 2 cells.
- T&B is associated with slightly higher inbreeding in the broader analysis.

## Current capability grade

- Grade C: Faithful execution requires sexed aquatic animals in full-sib families, a biosecurity-preserving TG/SG split, two genetically correlated environments, selective genotyping feeding ssGBLUP, and optimum-contribution mating. The current architecture cannot represent this joint population and information-flow state.

## Scenario-specific adjudication

### `corr_0p2` - initial NE-CE genetic correlation 0.2

- Supported winner set: T&B
- Ranking groups: T&B > TOP = RAN
- Answer status: REPORTED_EXACT
- Interpretation: T&B is highest: 74.86±3.18 versus TOP 73.38±2.06 and RAN 73.09±2.30.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.2.
- Caveats:
  - TOP and RAN are non-separated in the paper's factorial Tukey test.

### `corr_0p5` - initial NE-CE genetic correlation 0.5

- Supported winner set: T&B
- Ranking groups: T&B > TOP = RAN
- Answer status: REPORTED_EXACT
- Interpretation: T&B is highest: 80.82±2.30 versus TOP 78.69±2.41 and RAN 78.55±2.59.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.5.
- Caveats:
  - TOP and RAN are non-separated in the paper's factorial Tukey test.

### `corr_0p8` - initial NE-CE genetic correlation 0.8

- Supported winner set: T&B
- Ranking groups: T&B > TOP = RAN
- Answer status: REPORTED_EXACT
- Interpretation: T&B is highest: 83.52±3.81 versus RAN 81.74±2.85 and TOP 81.28±3.83.
- Fixed conditions:
  - Fix the initial NE-CE genetic correlation at 0.8.
- Caveats:
  - TOP and RAN are non-separated in the paper's factorial Tukey test despite RAN's slightly larger cell mean.
