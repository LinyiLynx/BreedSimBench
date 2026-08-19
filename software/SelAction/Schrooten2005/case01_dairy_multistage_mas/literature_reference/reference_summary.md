# Reviewer reference summary — SelAction_Schrooten2005_dairy_multistage_mas

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Genetic Progress in Multistage Dairy Cattle Breeding Schemes Using Genetic Markers
- Year: 2005
- Engine: SelAction
- Primary source: https://doi.org/10.3168/jds.S0022-0302(05)72826-5
- Full-text lead: not asserted
- Identifier: DOI 10.3168/jds.S0022-0302(05)72826-5

## Verified design interpretation

- Population: dairy cattle
- Program: multistage sire-selection program with optional marker information and embryo selection
- Decision: marker-information stage, embryo selection, and number of progeny-tested bulls
- Primary metric: annual genetic response in the breeding objective
- Horizon: deterministic steady-state annual response
- Replication semantics: deterministic selection-index calculation; no stochastic replicate count

Candidate abstractions:

- `conventional_multistage` — use pedigree and progeny-test information without markers
- `marker_early_stage` — add marker information before progeny testing
- `marker_plus_embryo_selection` — combine marker-assisted early selection with embryo-stage selection

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
