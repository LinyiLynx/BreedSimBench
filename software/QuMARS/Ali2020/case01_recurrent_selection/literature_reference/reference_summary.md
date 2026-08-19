# Reviewer reference summary — QuMARS_Ali2020_recurrent_selection

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Modeling and simulation of recurrent phenotypic and genomic selections in plant breeding under the presence of epistasis
- Year: 2020
- Engine: QuMARS
- Primary source: https://doi.org/10.1016/j.cj.2020.04.002
- Full-text lead: not asserted
- Identifier: DOI 10.1016/j.cj.2020.04.002

## Verified design interpretation

- Population: crop population model
- Program: recurrent phenotypic, marker-assisted, or genomic selection with epistasis
- Decision: selection method and prediction model
- Primary metric: genetic gain across recurrent cycles
- Horizon: short- and long-term recurrent-selection horizons
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `phenotypic_selection` — recycle candidates using observed phenotypes
- `marker_assisted_recurrent_selection` — select using marker-effect regression for detected loci
- `genomic_selection` — select using genome-wide prediction

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
