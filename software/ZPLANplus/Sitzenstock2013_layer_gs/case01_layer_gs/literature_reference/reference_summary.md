# Reviewer reference summary — ZPLANplus_Sitzenstock2013_layer_gs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Efficiency of genomic selection in an established commercial layer breeding program
- Year: 2013
- Engine: ZPLAN+
- Primary source: https://doi.org/10.1186/1297-9686-45-29
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC3750290/
- Identifier: DOI 10.1186/1297-9686-45-29

## Verified design interpretation

- Population: laying hens
- Program: commercial four-line layer breeding with optional genomic selection
- Decision: genomic-selection insertion point, calibration size, and number of genotyped candidates
- Primary metric: discounted profit over the evaluation horizon
- Horizon: 10 years
- Replication semantics: deterministic ZPLAN+ calculation

Candidate abstractions:

- `conventional_four_line` — retain the established phenotypic and sib-testing program
- `genomic_add_on` — add genomic information to the existing later-stage pathway
- `early_genomic_selection` — use genomic selection to make earlier selection decisions

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
