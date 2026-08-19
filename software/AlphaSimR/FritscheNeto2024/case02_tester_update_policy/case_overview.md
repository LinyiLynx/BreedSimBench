# AlphaSimR_FritscheNeto2024.case02_tester_update_policy

- Publication: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Grade: B
- Atomic question: Within the fixed traditional size-III reciprocal-recurrent-selection program, which tester policy maximizes mean true total genetic value of all HO hybrids at cycle 20: retaining the original three testers or replacing the three testers with the best current lines each cycle?
- Decision variable: `tester_update_policy`
- Candidate/domain: fixed_original_three, update_each_cycle
- Primary metric: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20
- Horizon: Three shared traditional RRS burn-in cycles followed by 20 traditional recurrent-selection cycles of equal duration.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The individual crossing and selection operations are generic, but the production architecture does not yet expose a first-class tester cohort whose replacement policy can be switched and audited across recurrent hybrid-rice cycles.
