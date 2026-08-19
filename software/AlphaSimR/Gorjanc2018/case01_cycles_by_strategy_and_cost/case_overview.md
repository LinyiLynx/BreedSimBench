# AlphaSimR_Gorjanc2018.case01_cycles_by_strategy_and_cost

- Publication: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Grade: C
- Atomic question: For each published selection-strategy and cost-regime scenario, how many recurrent population-improvement cycles per year maximize the year-20 genetic mean of doubled-haploid lines?
- Decision variable: `cycle_frequency_configuration`
- Candidate/domain: 1, 2, 3, 4, 5, 6
- Primary metric: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20 of the future breeding phase
- Horizon: Twenty-year burn-in followed by 20 years of two-part breeding-program evaluation.
- Evaluation scenarios: 6

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Every scenario is scored on doubled-haploid product-development lines, which AlphaSimPy cannot produce. The OCS scenarios additionally require AlphaMate-style joint contribution and cross-allocation optimization, another optimization state absent from the current architecture.
