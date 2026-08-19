# Reviewer reference summary — QuLine_Wang2007_gene_pyramiding

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Application of Population Genetic Theory and Simulation Models to Efficiently Pyramid Multiple Genes via Marker-Assisted Selection
- Year: 2007
- Engine: QuLine
- Primary source: https://doi.org/10.2135/cropsci2006.05.0341
- Full-text lead: not asserted
- Identifier: DOI 10.2135/cropsci2006.05.0341

## Verified design interpretation

- Population: self-pollinating crop model
- Program: marker-assisted pyramiding of multiple target genes
- Decision: cross topology, MAS stage sequence, and per-stage population size
- Primary metric: probability of obtaining the complete target genotype
- Horizon: through fixation of the desired gene pyramid
- Replication semantics: probability simulation runs specified in the article

Candidate abstractions:

- `single_cross_pyramiding` — combine target genes through a single-cross-derived pathway
- `backcross_pyramiding` — introgress and combine genes through backcrossing
- `topcross_pyramiding` — combine intermediate carriers through a topcross
- `sequential_pyramiding` — assemble subsets of genes before the final combination

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
