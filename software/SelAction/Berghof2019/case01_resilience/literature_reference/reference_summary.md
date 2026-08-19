# Reviewer reference summary — SelAction_Berghof2019_resilience

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Opportunities to Improve Resilience in Animal Breeding Programs
- Year: 2019
- Engine: SelAction
- Primary source: https://doi.org/10.3389/fgene.2018.00692
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6339870/
- Identifier: DOI 10.3389/fgene.2018.00692

## Verified design interpretation

- Population: pigs and dairy cattle
- Program: selection-index breeding with optional resilience indicators
- Decision: inclusion and economic weighting of a resilience indicator
- Primary metric: aggregate response to selection
- Horizon: steady-state annual response
- Replication semantics: deterministic SelAction calculations

Candidate abstractions:

- `production_index` — retain the existing production-oriented selection index
- `production_plus_resilience` — add a resilience indicator to the selection index
- `resilience_emphasis` — increase the relative economic emphasis on resilience

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
