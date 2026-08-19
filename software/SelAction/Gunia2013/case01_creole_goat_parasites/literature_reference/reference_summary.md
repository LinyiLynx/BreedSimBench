# Reviewer reference summary — SelAction_Gunia2013_creole_goat_parasites

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Simulated selection responses for breeding programs including resistance and resilience to parasites in Creole goats
- Year: 2013
- Engine: SelAction
- Primary source: https://doi.org/10.2527/jas.2011-5071
- Full-text lead: not asserted
- Identifier: DOI 10.2527/jas.2011-5071

## Verified design interpretation

- Population: Creole goats
- Program: overlapping-generation nucleus breeding for production and parasite adaptation
- Decision: breeding-objective trait set and selection-information source
- Primary metric: aggregate genetic response in the breeding objective
- Horizon: steady-state annual response in an overlapping nucleus
- Replication semantics: deterministic SelAction calculations

Candidate abstractions:

- `production_only` — select only for production performance
- `production_plus_resistance` — add direct parasite-resistance information
- `production_plus_resilience` — add resilience under parasite challenge
- `balanced_adaptation_index` — include production, resistance, and resilience in one index

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
