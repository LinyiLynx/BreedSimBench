# AlphaSimR_Lin2025.case04_prediction_model_class

- Publication: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Grade: B
- Atomic question: With F2 parent selection, F2 retraining and the mixed F2-plus-F5 training source held fixed, should the program use ridge regression or the publication's neural-network predictor to maximize terminal percentage gain after three cycles?
- Decision variable: `prediction_model_class`
- Candidate/domain: RR, NN
- Primary metric: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3
- Horizon: Three recurrent breeding cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

AI4B-V3 can represent the recurrent program and has ridge-regression genomic prediction, but it lacks a generic qualified neural-network prediction-model backend with the same stage-aware training and update semantics. Adding that reusable predictor capability would make the comparison executable.
