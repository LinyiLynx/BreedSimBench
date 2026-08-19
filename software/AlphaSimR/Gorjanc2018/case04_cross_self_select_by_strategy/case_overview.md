# AlphaSimR_Gorjanc2018.case04_cross_self_select_by_strategy

- Publication: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Grade: C
- Atomic question: At comparable annual cost and calendar time, does Cross-Select or Cross-Self-Select maximize the year-20 genetic mean of doubled-haploid lines under each published selection strategy?
- Decision variable: `population_improvement_seed_protocol`
- Candidate/domain: Cross-Select, Cross-Self-Select
- Primary metric: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20
- Horizon: Twenty-year burn-in followed by 20 years of equal-cost and equal-time protocol comparison.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

All three evaluation scenarios require exact doubled-haploid product-development lines, and the OCS scenario additionally requires unsupported optimal contribution and mate allocation.
