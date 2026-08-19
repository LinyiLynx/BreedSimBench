# Reviewer reference summary — SelAction_Pszczola2012_genomic_records

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Response to genomic selection: The Bulmer effect and the potential of genomic selection when the number of phenotypic records is limiting
- Year: 2012
- Engine: SelAction
- Primary source: https://doi.org/10.1186/1297-9686-44-26
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC3441475/
- Identifier: DOI 10.1186/1297-9686-44-26

## Verified design interpretation

- Population: dairy-cattle-like population model
- Program: conventional or genomic selection with a limited phenotyping stream
- Decision: selection system and number of phenotypic records supporting genomic prediction
- Primary metric: equilibrium response to selection
- Horizon: equilibrium and repeated-generation deterministic evaluation
- Replication semantics: deterministic SelAction calculations

Candidate abstractions:

- `conventional_selection` — select using traditional pedigree and phenotype information
- `genomic_selection_small_reference` — use genomic selection with a restricted reference population
- `genomic_selection_expanded_reference` — allocate more phenotypic records to genomic model training

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
