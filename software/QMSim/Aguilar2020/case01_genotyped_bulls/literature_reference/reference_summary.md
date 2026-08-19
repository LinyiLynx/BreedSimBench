# Reviewer reference summary — QMSim_Aguilar2020_genotyped_bulls

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Effect of genotyped bulls with different numbers of phenotyped progenies on quantitative trait loci detection and genomic evaluation in a simulated cattle population
- Year: 2020
- Engine: QMSim
- Primary source: https://doi.org/10.1111/asj.13432
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC7507195/
- Identifier: DOI 10.1111/asj.13432

## Verified design interpretation

- Population: cattle
- Program: genomic evaluation supported by genotyped bulls and progeny phenotypes
- Decision: number of phenotyped progeny per genotyped bull
- Primary metric: genomic evaluation accuracy
- Horizon: historical population plus evaluation generations
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `low_progeny_count` — spread phenotyping across bulls with few progeny per bull
- `moderate_progeny_count` — use an intermediate number of progeny per bull
- `high_progeny_count` — concentrate phenotyping on more progeny per genotyped bull

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
