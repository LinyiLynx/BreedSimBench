# Reviewer reference summary — QuLinePlus_HoyosVillegas2019_forage_half_sib

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: QuLinePlus: extending plant breeding strategy and genetic model simulation to cross-pollinated populations—case studies in forage breeding
- Year: 2019
- Engine: QuLinePlus
- Primary source: https://doi.org/10.1038/s41437-018-0156-0
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6461948/
- Identifier: DOI 10.1038/s41437-018-0156-0

## Verified design interpretation

- Population: cross-pollinated forage crop model
- Program: half-sib family recurrent selection
- Decision: among-family versus within-family selection allocation and number of selected parents
- Primary metric: cumulative response after recurrent selection
- Horizon: 50 recurrent-selection cycles
- Replication semantics: 100 simulation replicates

Candidate abstractions:

- `among_half_sib` — select parents primarily from half-sib family means
- `among_within_half_sib` — combine family-mean selection with within-family individual selection

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
