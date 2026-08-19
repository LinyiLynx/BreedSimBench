# AlphaSimR_Lin2025.case02_model_retraining_generation

- Publication: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Grade: B
- Atomic question: With F2 parent selection, ridge-regression prediction and a mixed F2-plus-F5 training set held fixed, should the genomic model be retrained at F2 or F5 to maximize terminal percentage gain in per-plant seed yield after three cycles?
- Decision variable: `model_retraining_generation`
- Candidate/domain: F2, F5
- Primary metric: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3
- Horizon: Three recurrent breeding cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The population state is representable, but AI4B-V3 lacks a reusable production binding for refreshing a genomic model from a named F2 or F5 stage while preserving the paper's training-source semantics. The missing route must be generic and stage-driven.
