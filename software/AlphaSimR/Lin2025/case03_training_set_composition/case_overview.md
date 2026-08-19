# AlphaSimR_Lin2025.case03_training_set_composition

- Publication: Simulations of genomic selection implementation pathways in common bean (Phaseolus vulgaris L.) using parametric and nonparametric models
- DOI: 10.1002/tpg2.70142
- Grade: B
- Atomic question: Should genomic prediction be trained from F2 records, F5 records, or a mixed F2-plus-F5 set, and does that choice change when parents are selected early at F2 versus late at F5?
- Decision variable: `training_set_composition`
- Candidate/domain: F2, F5, MIX
- Primary metric: terminal_seed_yield_gain_percent; mean percentage gain across simulation replicates; common-bean lines at the terminal evaluation of recurrent cycle 3; end of recurrent cycle 3
- Horizon: Three recurrent breeding cycles.
- Evaluation scenarios: 2

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The recurrent biological population is representable, but the production compiler and runtime do not yet expose a reusable training-population composition policy that selects F2 records, F5 records, or their mixture and updates it at named stages. Both conditioning scenarios require the same generic capability.
