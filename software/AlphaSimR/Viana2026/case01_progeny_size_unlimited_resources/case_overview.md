# AlphaSimR_Viana2026.case01_progeny_size_unlimited_resources

- Publication: Optimizing progeny size and number of crosses under genomic selection to capture the additive and epistatic effects
- DOI: 10.1007/s00122-026-05164-2
- Grade: C
- Atomic question: With 40 crosses fixed and no cap on total F2 individuals, which progeny size per cross—25, 50, 100 or 200—maximizes cumulative response after 50 years at each epistasis level?
- Decision variable: `f2_progeny_size_per_cross`
- Candidate/domain: 25, 50, 100, 200
- Primary metric: cumulative_response_to_selection; mean across stochastic simulation replicates; whole genomic-selection rice breeding population; after 50 years, genomic-selection cycle 10
- Horizon: 15-year traditional burn-in followed by 10 five-year genomic-selection cycles (50 future breeding years).
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires explicit cross/family identity, F2 family-size control, test-and-shelf lineage projection and additive-by-additive epistatic genetic values. The current architecture cannot represent that family and epistasis state.
