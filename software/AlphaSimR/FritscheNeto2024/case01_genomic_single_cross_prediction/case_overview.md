# AlphaSimR_FritscheNeto2024.case01_genomic_single_cross_prediction

- Publication: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Grade: B
- Atomic question: For the fixed size-III hybrid-rice program, does genomic prediction of all possible single crosses using an additive model produce a higher mean true total genetic value of all HO hybrids at cycle 20 than the traditional phenotypic reciprocal-recurrent-selection program?
- Decision variable: `hybrid_selection_scheme`
- Candidate/domain: TRAD_RRS, GS_A_RRS
- Primary metric: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20
- Horizon: Three shared traditional RRS burn-in cycles followed by 20 candidate-specific recurrent-selection cycles of equal duration.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The generic engine supports diploid founders, additive and dominance effects, recurrent crossing, phenotypic selection and genomic prediction, but the complete sex-pool-specific CMS/restorer hybrid-rice route and its all-cross genomic hybrid prediction loop are not yet exposed as one production capability.
