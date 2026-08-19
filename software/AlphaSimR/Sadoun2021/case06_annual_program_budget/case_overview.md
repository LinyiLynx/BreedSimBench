# AlphaSimR_Sadoun2021.case06_annual_program_budget

- Publication: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Grade: C
- Atomic question: Across the publication's balanced strategy, lambda, heritability and QTL-sampling blocks, does an average annual budget of EUR1.5 million or EUR3 million maximize marginal terminal genetic gain?
- Decision variable: `average_annual_program_budget`
- Candidate/domain: EUR1p5M, EUR3M
- Primary metric: terminal_genetic_gain; balanced marginal mean across the source factorial; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15
- Horizon: Three five-year breeding cycles (15 years).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The annual-budget decision changes crosses and stage-specific population sizes through an explicit cost model embedded in a doubled-haploid breeding pipeline. Current architecture cannot represent this economic-to-biological resource coupling faithfully.
