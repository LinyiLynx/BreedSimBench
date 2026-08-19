# Reviewer reference summary — Blib_Zhang2022_hybrid_testers

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Blib is a multi-module simulation platform for genetics studies and intelligent breeding
- Year: 2022
- Engine: Blib / ISB-B4H
- Primary source: https://doi.org/10.1038/s42003-022-04151-9
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC9630530/
- Identifier: DOI 10.1038/s42003-022-04151-9

## Verified design interpretation

- Population: hybrid crop model such as maize
- Program: two-heterotic-group hybrid breeding with tester choice
- Decision: tester identity or tester construction rule
- Primary metric: hybrid breeding efficiency
- Horizon: hybrid breeding cycles in Blib case study IV
- Replication semantics: simulation runs reported for the application module

Candidate abstractions:

- `elite_single_line_tester` — use an elite inbred from the opposite heterotic group as tester
- `broad_base_tester` — use a broader genetic tester representing the opposite pool
- `contrasting_tester` — choose a tester with contrasting allele composition

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
