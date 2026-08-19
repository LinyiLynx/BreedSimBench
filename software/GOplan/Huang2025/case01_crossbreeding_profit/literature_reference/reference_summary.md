# Reviewer reference summary — GOplan_Huang2025_crossbreeding_profit

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: GOplan: an R package for animal breeding program design via integrating Gene Flow and Bayesian optimization methods
- Year: 2025
- Engine: GOplan
- Primary source: https://doi.org/10.1093/g3journal/jkae284
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC11797026/
- Identifier: DOI 10.1093/g3journal/jkae284

## Verified design interpretation

- Population: livestock crossbreeding model
- Program: purebred nucleus connected to a commercial crossbreeding system
- Decision: time-indexed gene-flow and resource settings optimized by Bayesian optimization
- Primary metric: whole-system discounted profit
- Horizon: gene-flow investment horizon defined in the GOplan example
- Replication semantics: deterministic gene-flow evaluation inside Bayesian optimization

Candidate abstractions:

- `reference_structure` — evaluate the baseline nucleus and commercial crossbreeding design
- `nucleus_optimized` — optimize selection and resource settings inside the purebred nucleus
- `whole_system_optimized` — jointly optimize nucleus outputs and commercial crossbreeding flows

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
