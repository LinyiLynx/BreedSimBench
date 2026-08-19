# Reviewer reference summary — ZPLANplus_Lopez2016_swine_gs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Optimization of Swine Breeding Programs Using Genomic Selection with ZPLAN+
- Year: 2016
- Engine: ZPLAN+
- Primary source: https://doi.org/10.5713/ajas.15.0842
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC4852224/
- Identifier: DOI 10.5713/ajas.15.0842

## Verified design interpretation

- Population: pigs
- Program: swine nucleus breeding with conventional or genomic-selection architectures
- Decision: genomic-selection architecture and testing allocation
- Primary metric: discounted profit
- Horizon: ZPLAN+ investment period
- Replication semantics: deterministic gene-flow calculation

Candidate abstractions:

- `CS` — conventional selection program
- `GS1` — first genomic-selection architecture defined in the publication
- `GS2` — second genomic-selection architecture defined in the publication
- `GS3` — third genomic-selection architecture defined in the publication

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
