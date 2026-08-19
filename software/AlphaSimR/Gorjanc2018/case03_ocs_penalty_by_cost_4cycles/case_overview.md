# AlphaSimR_Gorjanc2018.case03_ocs_penalty_by_cost_4cycles

- Publication: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Grade: C
- Atomic question: At four recurrent OCS cycles per year, which evaluated penalty degree maximizes the year-20 genetic mean of doubled-haploid lines under each cost regime?
- Decision variable: `ocs_penalty_degree`
- Candidate/domain: 1, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85
- Primary metric: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20
- Horizon: Twenty-year burn-in followed by 20 years with four OCS cycles per year.
- Evaluation scenarios: 2

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The decision requires AlphaMate-style joint optimization of parent contributions and mate allocation and is scored on doubled-haploid lines; both the optimization form and DH state are outside current production support.
