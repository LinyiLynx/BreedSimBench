# AlphaSimR_FritscheNeto2024.case03_hybrid_prediction_kernel

- Publication: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Grade: B
- Atomic question: Within the fixed size-III genomic reciprocal-recurrent-selection program, does adding dominance to the genomic hybrid-prediction kernel improve mean true total genetic value of all HO hybrids at cycle 20 over the additive-only kernel?
- Decision variable: `hybrid_prediction_kernel`
- Candidate/domain: additive, additive_plus_dominance
- Primary metric: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20
- Horizon: Three shared traditional RRS burn-in cycles followed by 20 genomic recurrent-selection cycles of equal duration.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Additive and dominance marker kernels are individually representable, but the production compiler does not yet provide the complete hybrid-rice genomic single-cross prediction route with an auditable one-axis kernel switch and source-equivalent recurrent retraining.
