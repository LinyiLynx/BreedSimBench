# Reviewer reference - AlphaSimR_Sadoun2021.case04_cross_vs_progeny_reallocation

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Atomic decision: `budget_reallocation_mode`
- Primary endpoint: terminal_genetic_gain; balanced strategy marginal mean over the source factorial; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15

## Literature answer

- Supported winner set: fixed_cross_count_expand_progeny, fixed_progeny_expand_cross_count
- Ranking groups: fixed_cross_count_expand_progeny = fixed_progeny_expand_cross_count
- Answer status: STATISTICALLY_NONSEPARATED_TIE
- Interpretation: Both allocation modes are supported; their displayed marginal means are 18.0 and 17.9.

## Statistical and scientific caveats

- Do not convert the 0.1 raw difference into a unique winner.

## Current capability grade

- Grade C: The decision changes cross count and progeny-per-cross through the source's economic equations inside a doubled-haploid and usefulness-criterion program. Current architecture cannot represent this candidate-dependent resource-to-biological-state transformation.
