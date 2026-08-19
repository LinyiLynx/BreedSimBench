# AlphaSimR_Lin2025.case01_parent_selection_generation

- Publication: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Grade: B
- Atomic question: With ridge-regression genomic prediction, a mixed F2-plus-F5 training set, and model retraining at F2 held fixed, should recurrent parents be selected at F2 or F5 to maximize terminal percentage gain in per-plant seed yield after three cycles?
- Decision variable: `parent_selection_generation`
- Candidate/domain: F2, F5
- Primary metric: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3
- Horizon: Three recurrent breeding cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The founder genome and recurrent self-pollinated population are representable, but the production path lacks a reusable, qualified stage-specific parent-selection and F2/F5 training-update capability. This is a generic capability gap, not a case-name route.
