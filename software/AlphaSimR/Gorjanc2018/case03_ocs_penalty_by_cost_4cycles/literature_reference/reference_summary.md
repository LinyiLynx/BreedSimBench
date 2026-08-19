# Reviewer reference - AlphaSimR_Gorjanc2018.case03_ocs_penalty_by_cost_4cycles

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Atomic decision: `ocs_penalty_degree`
- Primary endpoint: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The gain-maximizing OCS penalty depends on cost regime: 40 degrees constrained and 25 degrees unconstrained.

## Statistical and scientific caveats

- Nonwinning candidate endpoint means are unavailable without digitizing the reviewer-only result figure.

## Current capability grade

- Grade C: The decision requires AlphaMate-style joint optimization of parent contributions and mate allocation and is scored on doubled-haploid lines; both the optimization form and DH state are outside current production support.

## Scenario-specific adjudication

### `constrained_4cycles` - constrained OCS at four cycles per year

- Supported winner set: 40
- Answer status: REPORTED_EXACT
- Interpretation: Forty degrees is the supported optimum and gives realized Ne 10.8.
- Fixed conditions:
  - Use 16 crosses and 160 candidates per cycle.
  - Retain the source contribution bounds and male-by-female crossing constraint.
- Caveats:
  - Only the optimum endpoint is text-exact.

### `unconstrained_4cycles` - unconstrained OCS at four cycles per year

- Supported winner set: 25
- Answer status: REPORTED_EXACT
- Interpretation: Twenty-five degrees is the supported optimum and gives realized Ne 11.3.
- Fixed conditions:
  - Use 64 crosses and 640 candidates per cycle.
  - Retain the source contribution bounds and male-by-female crossing constraint.
- Caveats:
  - Only the optimum endpoint is text-exact.
