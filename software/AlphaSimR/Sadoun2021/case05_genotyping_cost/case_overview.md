# AlphaSimR_Sadoun2021.case05_genotyping_cost

- Publication: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Grade: C
- Atomic question: Across the publication's balanced genomic-strategy blocks, does reducing per-individual genotyping cost from EUR37 to EUR10 increase marginal terminal genetic gain?
- Decision variable: `individual_genotyping_cost`
- Candidate/domain: EUR37, EUR10
- Primary metric: terminal_genetic_gain; balanced marginal mean across genomic strategy and source scenario blocks; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15
- Horizon: Three five-year breeding cycles (15 years).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Changing per-sample genotyping price changes feasible biological population sizes through the publication's cost model in a doubled-haploid program. The current architecture cannot couple an economic parameter to these stage-specific population transitions.
