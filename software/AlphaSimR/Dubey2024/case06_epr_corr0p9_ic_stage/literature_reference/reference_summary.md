# Reviewer reference - AlphaSimR_Dubey2024.case06_epr_corr0p9_ic_stage

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Harnessing monocrop breeding strategies for intercrops
- DOI: 10.3389/fpls.2024.1394413
- Atomic decision: `intercrop_testing_entry_stage`
- Primary endpoint: mean_intercrop_genetic_value; mean across 36 combinations and 100 iterations; 36 intercrop combinations evaluated in EYT; breeding cycle 20

## Literature answer

- Supported winner set: AYT
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: AYT maximizes the primary cycle-20 mean in all heritability scenarios; EYT is additionally practical-acceptable at heritability 0.3 and 0.5.

## Statistical and scientific caveats

- The AYT/EYT practical sets at low and medium heritability are not formal statistical ties and do not replace AYT as the primary-metric winner.
- Exact cycle-20 cell means were not transcribed.

## Current capability grade

- Grade C: Faithful execution requires two coupled component-crop populations, explicit intercrop combinations, doubled-haploid or ear/pod-to-row fixation, and stage-specific monocrop/intercrop phenotyping. The current architecture cannot represent those joint biological states and transitions.

## Scenario-specific adjudication

### `h2_0p3` - trait heritability 0.3

- Supported winner set: AYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: AYT has the highest cycle-20 mean; the authors also regard EYT as a practical entry-stage option.
- Fixed conditions:
  - Fix trait heritability at 0.3.
- Caveats:
  - The practical acceptable set is not a formal statistical tie and does not replace the primary-metric winner.

### `h2_0p5` - trait heritability 0.5

- Supported winner set: AYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: AYT has the highest cycle-20 mean; the authors also regard EYT as a practical entry-stage option.
- Fixed conditions:
  - Fix trait heritability at 0.5.
- Caveats:
  - The practical acceptable set is not a formal statistical tie and does not replace the primary-metric winner.

### `h2_0p9` - trait heritability 0.9

- Supported winner set: AYT
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: AYT is the supported entry stage and its advantage is more pronounced.
- Fixed conditions:
  - Fix trait heritability at 0.9.
- Caveats:
  - The general Discussion's EYT recommendation is less method-specific than Results §3.1.2.
