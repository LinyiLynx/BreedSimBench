# Reviewer reference summary — APSIM-QUGENE_Chapman2003_dryland_strategy

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Evaluating Plant Breeding Strategies by Simulating Gene Action and Dryland Environment Effects
- Year: 2003
- Engine: APSIM-Sorg + QU-GENE
- Primary source: https://doi.org/10.2134/agronj2003.9900
- Full-text lead: not asserted
- Identifier: DOI 10.2134/agronj2003.9900

## Verified design interpretation

- Population: sorghum
- Program: recurrent selection evaluated across sampled dryland target environments
- Decision: selection strategy and target-environment sampling design
- Primary metric: expected genetic response across the target population of environments
- Horizon: breeding cycles and environment sequences defined in the article
- Replication semantics: Monte Carlo environment and genetic replicates reported in the article

Candidate abstractions:

- `phenotype_led_strategy` — select from field phenotypes across the sampled target environments
- `gene_informed_strategy` — use modeled gene effects together with environment simulation in selection
- `environment_targeted_strategy` — weight selection toward a defined subset of dryland environment types

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
