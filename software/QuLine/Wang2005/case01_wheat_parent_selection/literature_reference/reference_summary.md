# Reviewer reference summary — QuLine_Wang2005_wheat_parent_selection

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Using computer simulation of the selection process and known gene information to assist in parental selection in wheat quality breeding
- Year: 2005
- Engine: QuLine
- Primary source: https://doi.org/10.1071/AR04285
- Full-text lead: not asserted
- Identifier: DOI 10.1071/AR04285

## Verified design interpretation

- Population: wheat
- Program: quality breeding through parent choice and multigeneration line selection
- Decision: parental combination and use of known gene information
- Primary metric: probability of recovering the target quality genotype
- Horizon: one complete line-development pathway
- Replication semantics: simulation runs reported in the article

Candidate abstractions:

- `phenotype_only_parent_choice` — choose parents using phenotype and pedigree without explicit target-gene states
- `gene_informed_parent_choice` — choose parents using known quality-gene information and simulated segregation
- `target_genotype_cross_ranking` — rank crosses by simulated probability of recovering the desired multilocus genotype

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
