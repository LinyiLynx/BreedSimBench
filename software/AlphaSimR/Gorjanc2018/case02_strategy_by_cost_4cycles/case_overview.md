# AlphaSimR_Gorjanc2018.case02_strategy_by_cost_4cycles

- Publication: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Grade: C
- Atomic question: At four recurrent cycles per year, which population-improvement selection strategy maximizes the year-20 genetic mean of doubled-haploid lines under each published cost regime?
- Decision variable: `population_improvement_selection_strategy`
- Candidate/domain: TwoPartTS, TwoPartTSplus, TwoPartOCS
- Primary metric: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20
- Horizon: Twenty-year burn-in followed by 20 years at four recurrent cycles per year.
- Evaluation scenarios: 2

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

All strategies are scored on unsupported doubled-haploid lines, and the OCS candidate additionally requires an unsupported joint contribution and mating-plan optimizer.
