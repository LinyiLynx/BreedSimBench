# Reviewer reference summary — QuHybrid_Zhang2012_provitamin_maize

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Probability of success of breeding strategies for improving pro-vitamin A content in maize
- Year: 2012
- Engine: QuHybrid
- Primary source: https://doi.org/10.1007/s00122-012-1828-4
- Full-text lead: not asserted
- Identifier: DOI 10.1007/s00122-012-1828-4

## Verified design interpretation

- Population: maize
- Program: hybrid breeding for provitamin-A biofortification
- Decision: breeding strategy, marker use, and population size
- Primary metric: probability of reaching the provitamin-A target
- Horizon: through production and testing of candidate hybrids
- Replication semantics: probability simulation runs reported in the article

Candidate abstractions:

- `phenotypic_hybrid_breeding` — select parental lines and hybrids from phenotype information
- `marker_assisted_hybrid_breeding` — track known favorable alleles during line and hybrid development
- `combined_marker_phenotype` — combine marker enrichment with later phenotypic hybrid testing

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
