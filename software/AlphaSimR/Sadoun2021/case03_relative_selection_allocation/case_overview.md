# AlphaSimR_Sadoun2021.case03_relative_selection_allocation

- Publication: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Grade: C
- Atomic question: For the GPSopt.n2 program, which relative allocation of selection intensity between steps 3 and 4—lambda 0.25, 0.5 or 0.75—maximizes marginal terminal genetic gain?
- Decision variable: `relative_selection_allocation_lambda`
- Candidate/domain: lambda_0p25, lambda_0p5, lambda_0p75
- Primary metric: terminal_genetic_gain; balanced strategy-by-lambda marginal mean; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15
- Horizon: Three five-year breeding cycles (15 years).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires the doubled-haploid wheat state, stage-specific selection rates and usefulness-criterion cross optimization, with downstream population sizes determined by an economic model. The current architecture cannot express the full state and coupling.
