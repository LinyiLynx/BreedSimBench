# Reviewer reference summary — PyBrOpS_Shrote2024_multiobjective_ocs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: PyBrOpS: a Python package for breeding program simulation and optimization for multi-objective breeding
- Year: 2024
- Engine: PyBrOpS
- Primary source: https://doi.org/10.1093/g3journal/jkae199
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC11457082/
- Identifier: DOI 10.1093/g3journal/jkae199

## Verified design interpretation

- Population: wheat
- Program: multi-trait optimal-contribution parent and cross selection
- Decision: parental contribution vector and point selected from the Pareto frontier
- Primary metric: Pareto vector of multi-trait gain and group coancestry
- Horizon: one optimized crossing cycle with simulation-ready continuation
- Replication semantics: optimization repetitions and stochastic simulation settings reported in the article

Candidate abstractions:

- `gain_emphasis` — choose a Pareto solution emphasizing predicted multi-trait gain
- `balanced_tradeoff` — choose an intermediate gain-relatedness compromise
- `diversity_emphasis` — choose a Pareto solution emphasizing low group coancestry

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
