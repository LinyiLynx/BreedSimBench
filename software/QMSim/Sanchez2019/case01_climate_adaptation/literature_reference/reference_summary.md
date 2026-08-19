# Reviewer reference summary — QMSim_Sanchez2019_climate_adaptation

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Genomic selection strategies for breeding adaptation and production in dairy cattle under climate change
- Year: 2019
- Engine: QMSim
- Primary source: https://doi.org/10.1038/s41437-019-0207-1
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6781144/
- Identifier: DOI 10.1038/s41437-019-0207-1

## Verified design interpretation

- Population: dairy cattle
- Program: genomic selection from divergent production and adaptation lines
- Decision: source-line contribution and multi-trait selection emphasis
- Primary metric: aggregate response in production and adaptation
- Horizon: multi-generation genomic-selection horizon
- Replication semantics: 5 stochastic replicates

Candidate abstractions:

- `production_only` — select primarily for production in the production line
- `adaptation_only` — select primarily for adaptation in the adapted line
- `joint_genomic_selection` — combine lines and select on an index of production and adaptation

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
