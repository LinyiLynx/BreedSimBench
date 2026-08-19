# Reviewer reference summary — POPSIM_Weng2011_white_spruce_testing

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Allocation of varietal testing efforts for implementing conifer multi-varietal forestry using white spruce as a model species
- Year: 2011
- Engine: POPSIM
- Primary source: https://doi.org/10.1007/s13595-011-0014-1
- Full-text lead: not asserted
- Identifier: DOI 10.1007/s13595-011-0014-1

## Verified design interpretation

- Population: white spruce
- Program: multi-varietal forestry with family and clonal varietal testing
- Decision: number of families, varieties per family, and ramets per variety
- Primary metric: expected genetic gain of the deployed varietal mixture
- Horizon: one testing and deployment decision
- Replication semantics: stochastic POPSIM replicates reported in the article

Candidate abstractions:

- `broad_family_sampling` — test more families with fewer varieties or ramets per family
- `deep_variety_testing` — test fewer families with more varieties and ramets
- `balanced_allocation` — balance family breadth, variety depth, and replication
- `status_number_constrained_optimum` — optimize the allocation under an explicit diversity constraint

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
