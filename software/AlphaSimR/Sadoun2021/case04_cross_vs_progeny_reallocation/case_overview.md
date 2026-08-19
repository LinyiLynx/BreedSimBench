# AlphaSimR_Sadoun2021.case04_cross_vs_progeny_reallocation

- Publication: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Grade: C
- Atomic question: Under GPSopt, should the fixed budget be used to hold cross count constant and increase progeny per cross, or to hold progeny size constant and increase the number of crosses, to maximize marginal terminal genetic gain?
- Decision variable: `budget_reallocation_mode`
- Candidate/domain: fixed_cross_count_expand_progeny, fixed_progeny_expand_cross_count
- Primary metric: terminal_genetic_gain; balanced strategy marginal mean over the source factorial; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15
- Horizon: Three five-year breeding cycles (15 years).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The decision changes cross count and progeny-per-cross through the source's economic equations inside a doubled-haploid and usefulness-criterion program. Current architecture cannot represent this candidate-dependent resource-to-biological-state transformation.
