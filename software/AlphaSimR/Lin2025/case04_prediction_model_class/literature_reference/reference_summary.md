# Reviewer reference - AlphaSimR_Lin2025.case04_prediction_model_class

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Atomic decision: `prediction_model_class`
- Primary endpoint: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3

## Literature answer

- Supported winner set: RR
- Ranking groups: RR > NN
- Answer status: REPORTED_EXACT_SINGLE_WINNER
- Interpretation: Ridge regression is the source-supported winner, 17% versus 11% for the neural network.

## Statistical and scientific caveats

- No claim is made for other training-source or retraining configurations.

## Current capability grade

- Grade B: AI4B-V3 can represent the recurrent program and has ridge-regression genomic prediction, but it lacks a generic qualified neural-network prediction-model backend with the same stage-aware training and update semantics. Adding that reusable predictor capability would make the comparison executable.
