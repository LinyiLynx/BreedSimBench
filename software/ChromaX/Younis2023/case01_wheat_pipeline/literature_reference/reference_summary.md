# Reviewer reference summary — ChromaX_Younis2023_wheat_pipeline

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: ChromaX: a fast and scalable breeding program simulator
- Year: 2023
- Engine: ChromaX
- Primary source: https://doi.org/10.1093/bioinformatics/btad691
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC10709540/
- Identifier: DOI 10.1093/bioinformatics/btad691

## Verified design interpretation

- Population: wheat
- Program: multistage doubled-haploid wheat testing pipeline
- Decision: selection information and retention intensity at headrow and yield-trial stages
- Primary metric: genetic gain of advanced lines
- Horizon: repeated DH pipeline cycles
- Replication semantics: stochastic replicates in the ChromaX wheat example

Candidate abstractions:

- `phenotypic_pipeline` — use phenotype-led selection through headrow and yield trials
- `early_genomic_screen` — apply genomic screening before preliminary yield trials
- `stagewise_hybrid_pipeline` — combine early genomic screening with later phenotypic trials

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
