# Reviewer reference summary — genomicSimulation_Villiers2022_wheat_selection

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: genomicSimulation: fast R functions for stochastic simulation of breeding programs
- Year: 2022
- Engine: genomicSimulation
- Primary source: https://doi.org/10.1093/g3journal/jkac216
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC9526041/
- Identifier: DOI 10.1093/g3journal/jkac216

## Verified design interpretation

- Population: wheat
- Program: nonoverlapping self-pollinated breeding cycles using real founder genotypes
- Decision: selection scope at the early and later selfing stages
- Primary metric: mean genetic breeding value over cycles
- Horizon: repeated nonoverlapping breeding cycles
- Replication semantics: 10 stochastic replicates per condition

Candidate abstractions:

- `across_all_lines` — select the top fraction across the complete generation
- `within_family` — apply the same selection fraction independently within each family

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
