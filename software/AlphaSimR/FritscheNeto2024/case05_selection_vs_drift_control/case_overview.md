# AlphaSimR_FritscheNeto2024.case05_selection_vs_drift_control

- Publication: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Grade: B
- Atomic question: In the fixed traditional size-III program with three original testers, does phenotypically selecting the top parents produce a higher mean true total genetic value of all HO hybrids at cycle 20 than choosing parents at random?
- Decision variable: `hybrid_parent_choice_rule`
- Candidate/domain: phenotypic_top_P, random_P
- Primary metric: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20
- Horizon: Three shared traditional RRS burn-in cycles followed by 20 traditional recurrent-selection or matched-drift cycles of equal duration.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Random and top-ranked parent sampling are generic primitives, but production does not yet package the paper's sex-pool-specific traditional hybrid-rice cycle with a one-axis auditable parent-choice switch and matched tester feedback.
