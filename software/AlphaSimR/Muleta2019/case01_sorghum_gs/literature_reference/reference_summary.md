# Reviewer reference summary — AlphaSimR_Muleta2019_sorghum_gs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Optimizing Genomic Selection for a Sorghum Breeding Program in Haiti: A Simulation Study
- Year: 2019
- Engine: AlphaSimR
- Primary source: https://doi.org/10.1534/g3.118.200932
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC6385988/
- Identifier: DOI 10.1534/g3.118.200932

## Verified design interpretation

- Population: sorghum
- Program: recurrent population improvement embedded in the Chibas sorghum breeding program
- Decision: training-population design, genomic-selection insertion point, and cycle configuration
- Primary metric: rate of genetic gain
- Horizon: multi-cycle breeding horizon used in the publication
- Replication semantics: 100 stochastic replicates

Candidate abstractions:

- `phenotypic_recurrent_selection` — continue the phenotype-led recurrent-selection pathway
- `genomic_parent_selection` — use genomic predictions to select parents within the existing program
- `rapid_genomic_recycling` — recycle parents through a shortened genomic-selection cycle

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
