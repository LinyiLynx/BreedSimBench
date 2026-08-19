# Reviewer reference summary — ZPLANplus_Haile2021_borana_goat

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Optimizing breeding structures and related management in community-based goat breeding programs in the Borana pastoral system of Ethiopia
- Year: 2021
- Engine: ZPLAN+
- Primary source: https://doi.org/10.1016/j.livsci.2021.104819
- Full-text lead: not asserted
- Identifier: DOI 10.1016/j.livsci.2021.104819

## Verified design interpretation

- Population: Borana pastoral goats
- Program: community-based goat breeding program
- Decision: index trait set, buck-to-doe ratio, survival, and nucleus or base population size
- Primary metric: discounted profit
- Horizon: ZPLAN+ investment period
- Replication semantics: deterministic gene-flow calculation

Candidate abstractions:

- `current_community_design` — represent the current or reference community breeding structure
- `optimized_selection_index` — improve the trait index while retaining the reference structure
- `optimized_structure_management` — jointly change index, population structure, and reproductive management

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
