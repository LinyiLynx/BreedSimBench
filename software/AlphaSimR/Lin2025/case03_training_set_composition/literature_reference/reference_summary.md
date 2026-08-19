# Reviewer reference - AlphaSimR_Lin2025.case03_training_set_composition

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Atomic decision: `training_set_composition`
- Primary endpoint: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The raw-mean optimum is MIX for early F2 parent selection and F5 training for late F5 parent selection.

## Statistical and scientific caveats

- A single global winner would be incorrect because the selected-parent generation changes the supported training-source optimum.
- MIX versus F2 in the early scenario is not accompanied by a reported pairwise significance test.

## Current capability grade

- Grade B: The recurrent biological population is representable, but the production compiler and runtime do not yet expose a reusable training-population composition policy that selects F2 records, F5 records, or their mixture and updates it at named stages. Both conditioning scenarios require the same generic capability.

## Scenario-specific adjudication

### `early_parent_selection_f2` - Early parent selection at F2

- Supported winner set: MIX
- Ranking groups: MIX > F2 > F5
- Answer status: RAW_MEAN_WINNER_PAIRWISE_SIGNIFICANCE_UNREPORTED
- Interpretation: MIX has the largest displayed mean, narrowly above F2; F5 performs substantially worse.
- Fixed conditions:
  - Select recurrent parents at F2.
  - Retrain the ridge-regression model at F2.
- Caveats:
  - The publication does not report a separate pairwise test for MIX versus F2, so MIX is the raw-mean winner rather than a claimed significant winner.

### `late_parent_selection_f5` - Late parent selection at F5

- Supported winner set: F5
- Ranking groups: F5 > MIX > F2
- Answer status: REPORTED_EXACT_SINGLE_WINNER
- Interpretation: F5-derived training has the largest terminal mean in the late-selection scenario.
- Fixed conditions:
  - Select recurrent parents at F5.
  - Retrain the ridge-regression model at F5.
- Caveats:
  - The ranking follows the terminal means reported for the matched late-selection pathways.
