# AlphaSimR_Viana2026.case02_cross_progeny_allocation_budget4000

- Publication: Optimizing progeny size and number of crosses under genomic selection to capture the additive and epistatic effects
- DOI: 10.1007/s00122-026-05164-2
- Grade: C
- Atomic question: Under a strict budget of 4,000 F2 individuals per cycle, which feasible coupled allocation of cross count and progeny size gives the best long-term response at each epistasis level?
- Decision variable: `cross_progeny_allocation`
- Candidate/domain: crosses160_progeny25, crosses80_progeny50, crosses40_progeny100, crosses20_progeny200
- Primary metric: cumulative_response_to_selection; mean across stochastic simulation replicates; whole genomic-selection rice breeding population; after 50 years, genomic-selection cycle 10
- Horizon: 15-year traditional burn-in followed by 10 five-year genomic-selection cycles (50 future breeding years).
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The allocation requires explicit cross and family identity, exact F2 family sizes, a strict per-cycle total-individual constraint, test-and-shelf lineage projection, and additive-by-additive epistasis. The current architecture cannot represent this coupled optimization state.
