# Reviewer reference summary — QuLinePlus_Lin2023_drybean_gain

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Simulations of rate of genetic gain in dry bean breeding programs
- Year: 2023
- Engine: QuLinePlus
- Primary source: https://doi.org/10.1007/s00122-023-04244-x
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC9859924/
- Identifier: DOI 10.1007/s00122-023-04244-x

## Verified design interpretation

- Population: dry bean
- Program: self-pollinated line-development program with conventional, speed-breeding, or genomic-selection pathways
- Decision: technology pathway, generation-advance method, and parent number
- Primary metric: rate of genetic gain per year
- Horizon: 10 recurrent cycles
- Replication semantics: 50 simulation runs

Candidate abstractions:

- `conventional_breeding` — standard seasonal generation advance and phenotypic selection
- `speed_breeding` — rapid generation advance with phenotypic selection
- `genomic_selection` — use genomic prediction to recycle or advance candidates

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
