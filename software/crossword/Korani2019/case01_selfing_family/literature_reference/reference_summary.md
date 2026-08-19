# Reviewer reference summary — crossword_Korani2019_selfing_family

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Crossword: A data-driven simulation language for the design of genetic-mapping experiments and breeding strategies
- Year: 2019
- Engine: crossword
- Primary source: https://doi.org/10.1038/s41598-018-38348-y
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6416259/
- Identifier: DOI 10.1038/s41598-018-38348-y

## Verified design interpretation

- Population: self-pollinating crop model using empirical genomic inputs
- Program: selfing-family design for phenotyping or genomic selection
- Decision: number of selfing generations and individuals per family
- Primary metric: accuracy of the breeding or mapping inference
- Horizon: specified number of selfing generations
- Replication semantics: stochastic simulation runs reported in the article

Candidate abstractions:

- `large_early_family` — phenotype a larger family after few selfing generations
- `small_advanced_family` — advance more selfing generations before phenotyping a smaller family
- `balanced_family_design` — balance family size and homozygosity under a fixed plant budget

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
