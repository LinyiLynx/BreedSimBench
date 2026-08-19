# Reviewer reference summary — SelAction_Janssen2019_salmon_genotyping

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Economic optimization of full-sib test group size and genotyping effort in a breeding program for Atlantic salmon
- Year: 2019
- Engine: SelAction
- Primary source: https://doi.org/10.1186/s12711-019-0491-5
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6724325/
- Identifier: DOI 10.1186/s12711-019-0491-5

## Verified design interpretation

- Population: Atlantic salmon
- Program: family-based aquaculture breeding with full-sib testing and genomic relationship recovery
- Decision: number of full-sibs tested and number or fraction genotyped
- Primary metric: discounted economic return
- Horizon: discounted breeding-program horizon used in the article
- Replication semantics: deterministic SelAction and economic calculations

Candidate abstractions:

- `small_test_low_genotyping` — use a small full-sib test group and limited genotyping
- `large_test_low_genotyping` — increase test-group size without matching genotyping effort
- `small_test_high_genotyping` — prioritize genotyping within a smaller test group
- `jointly_optimized_design` — optimize both test-group and genotyping counts under cost constraints

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
