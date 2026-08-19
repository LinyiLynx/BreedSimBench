# Reviewer reference - AlphaSimR_Lin2025.case02_model_retraining_generation

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Atomic decision: `model_retraining_generation`
- Primary endpoint: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3

## Literature answer

- Supported winner set: F2, F5
- Ranking groups: F2 = F5
- Answer status: REPORTED_MEAN_TIE
- Interpretation: F2 and F5 retraining are tied at the displayed terminal mean of 17%.

## Statistical and scientific caveats

- This is a reported mean tie, not proof that the two stochastic response distributions are equivalent.

## Current capability grade

- Grade B: The population state is representable, but AI4B-V3 lacks a reusable production binding for refreshing a genomic model from a named F2 or F5 stage while preserving the paper's training-source semantics. The missing route must be generic and stage-driven.
