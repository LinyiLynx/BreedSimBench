# Reviewer reference summary — SIMplyBee_Obsteter2023_mating_control

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: SIMplyBee: an R package to simulate honeybee populations and breeding programs
- Year: 2023
- Engine: SIMplyBee
- Primary source: https://doi.org/10.1186/s12711-023-00798-y
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC10169377/
- Identifier: DOI 10.1186/s12711-023-00798-y

## Verified design interpretation

- Population: honeybees
- Program: queen selection with polyandry, mating stations, and colony-level phenotypes
- Decision: mating-station drone-source design and timing of queen selection
- Primary metric: colony breeding-value response
- Horizon: multiple honeybee breeding cycles
- Replication semantics: stochastic replicates in package case studies

Candidate abstractions:

- `uncontrolled_mating` — allow queens to mate from the background population
- `single_source_mating_station` — stock a mating station from one selected drone-producing source
- `multi_source_mating_station` — use multiple selected drone-producing colonies at the station

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
