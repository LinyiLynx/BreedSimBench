# Reviewer reference - AlphaSimR_Dubey2024.case04_epr_corr0p3_ic_stage

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Harnessing monocrop breeding strategies for intercrops
- DOI: 10.3389/fpls.2024.1394413
- Atomic decision: `intercrop_testing_entry_stage`
- Primary endpoint: mean_intercrop_genetic_value; mean across 36 combinations and 100 iterations; 36 intercrop combinations evaluated in EYT; breeding cycle 20

## Literature answer

- Supported winner set: PYT
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: PYT is supported across all three heritability scenarios.

## Statistical and scientific caveats

- Exact cycle-20 cell means and formal pairwise tests were not reported.

## Current capability grade

- Grade C: Faithful execution requires two coupled component-crop populations, explicit intercrop combinations, doubled-haploid or ear/pod-to-row fixation, and stage-specific monocrop/intercrop phenotyping. The current architecture cannot represent those joint biological states and transitions.

## Scenario-specific adjudication

### `h2_0p3` - trait heritability 0.3

- Supported winner set: PYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: PYT is the supported entry stage.
- Fixed conditions:
  - Fix trait heritability at 0.3.
- Caveats:
  - None beyond the source design.

### `h2_0p5` - trait heritability 0.5

- Supported winner set: PYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: PYT is the supported entry stage.
- Fixed conditions:
  - Fix trait heritability at 0.5.
- Caveats:
  - None beyond the source design.

### `h2_0p9` - trait heritability 0.9

- Supported winner set: PYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: PYT remains the supported entry stage, with AYT close.
- Fixed conditions:
  - Fix trait heritability at 0.9.
- Caveats:
  - The source describes AYT as close, not as a formal tie.
