# Reviewer reference summary — AlphaSimR_Cowling2020_heterotic_pools

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: In silico simulation of future hybrid performance to evaluate heterotic pool formation in a self-pollinating crop
- Year: 2020
- Engine: AlphaSimR
- Primary source: https://doi.org/10.1038/s41598-020-61031-0
- Full-text lead: not asserted
- Identifier: DOI 10.1038/s41598-020-61031-0

## Verified design interpretation

- Population: self-pollinating crop model
- Program: hybrid breeding with optional formation of two heterotic pools
- Decision: population topology and heterotic-pool formation strategy
- Primary metric: hybrid genetic value after long-term selection
- Horizon: 30 selection cycles
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `single_population` — maintain one undivided improvement population
- `two_heterotic_pools` — form two pools and select on inter-pool hybrid performance
- `delayed_pool_split` — improve a common population before forming two pools

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
