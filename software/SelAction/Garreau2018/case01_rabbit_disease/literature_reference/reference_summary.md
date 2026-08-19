# Reviewer reference summary — SelAction_Garreau2018_rabbit_disease

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Genetic Parameters for Resistance to Non-specific Diseases and Production Traits Measured in Challenging and Selection Environments; Application to a Rabbit Case
- Year: 2018
- Engine: SelAction
- Primary source: https://doi.org/10.3389/fgene.2018.00467
- Full-text lead: not asserted
- Identifier: DOI 10.3389/fgene.2018.00467

## Verified design interpretation

- Population: meat rabbits
- Program: closed nucleus with selection- and challenge-environment records
- Decision: traits and environments included in the selection index
- Primary metric: annual genetic response in the target objective
- Horizon: steady-state annual response
- Replication semantics: deterministic SelAction calculations

Candidate abstractions:

- `resistance_selection_challenge` — select resistance using records from the challenging environment
- `resistance_selection_routine` — select resistance using records from the selection environment
- `resistance_combined` — combine resistance information from both environments
- `production_selection` — select on production traits as the comparator objective

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
