# Reviewer reference summary — DeltaGen_Jahufer2018_ryegrass_strategy

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: DeltaGen: A Comprehensive Decision Support Tool for Plant Breeders
- Year: 2018
- Engine: DeltaGen
- Primary source: https://doi.org/10.2135/cropsci2017.07.0456
- Full-text lead: not asserted
- Identifier: DOI 10.2135/cropsci2017.07.0456

## Verified design interpretation

- Population: perennial ryegrass
- Program: half-sib forage breeding evaluated with real trial estimates
- Decision: selection method and stage-specific testing intensity
- Primary metric: predicted genetic gain per cycle
- Horizon: one decision cycle with long-term projection fields
- Replication semantics: deterministic prediction from estimated genetic parameters

Candidate abstractions:

- `individual_phenotypic_selection` — select individuals directly from phenotypic performance
- `family_mean_selection` — select using half-sib family means
- `among_within_family` — combine among-family and within-family selection

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
