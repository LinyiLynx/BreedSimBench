# AlphaSimR_Seck2024.case05_genomic_vs_phenotypic_selection

- Publication: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Grade: C
- Atomic question: With a five-year parent-recycling interval fixed, does genomic selection or the phenotypic baseline maximize gain per year over the first 15 years at each GEI variance level?
- Decision variable: `selection_information_system`
- Candidate/domain: phenotypic_baseline, genomic_5_year
- Primary metric: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15
- Horizon: 30 future breeding years, with the primary comparison calculated over the first 15 years.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires the paper's multi-environment GxE state, annual overlapping cohorts and exact rice stage topology even for the five-year genomic branch. Those biological states are outside the current architecture.
