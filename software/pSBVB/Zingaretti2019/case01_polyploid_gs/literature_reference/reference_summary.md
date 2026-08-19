# Reviewer reference summary — pSBVB_Zingaretti2019_polyploid_gs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: pSBVB: A Versatile Simulation Tool To Evaluate Genomic Selection in Polyploid Species
- Year: 2019
- Engine: pSBVB
- Primary source: https://doi.org/10.1534/g3.118.200942
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6385978/
- Identifier: DOI 10.1534/g3.118.200942

## Verified design interpretation

- Population: tetraploid potato and octoploid strawberry
- Program: polyploid genomic-selection evaluation
- Decision: training-population size, marker density, and genotype-effect model
- Primary metric: genomic prediction accuracy
- Horizon: training and validation generations in the package case studies
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `low_density_small_training` — use a sparse marker panel and small training set
- `high_density_small_training` — increase marker density while retaining a small training set
- `low_density_large_training` — prioritize additional training individuals
- `high_density_large_training` — combine a dense marker panel with an expanded training set

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
