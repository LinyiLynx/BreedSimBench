# Reviewer reference summary — SelAction_Okeno2024_indigenous_chicken

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Evaluation of selection strategies in dual-purpose and specialized breeding of indigenous chicken
- Year: 2024
- Engine: SelAction
- Primary source: https://doi.org/10.1016/j.psj.2024.103916
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC11637208/
- Identifier: DOI 10.1016/j.psj.2024.103916

## Verified design interpretation

- Population: indigenous chickens
- Program: two-tier closed nucleus for dual-purpose or specialized chicken breeding
- Decision: breeding goal and traits included in the selection index
- Primary metric: aggregate annual genetic response
- Horizon: steady-state annual response in a two-tier program
- Replication semantics: deterministic SelAction calculations

Candidate abstractions:

- `dual_purpose` — select jointly for meat and egg production
- `meat_specialized` — specialize the nucleus toward growth and meat performance
- `layer_specialized` — specialize the nucleus toward egg production

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
