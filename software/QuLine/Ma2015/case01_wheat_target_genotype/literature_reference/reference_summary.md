# Reviewer reference summary — QuLine_Ma2015_wheat_target_genotype

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Using the UK reference population Avalon × Cadenza as a platform to compare breeding strategies in elite Western European bread wheat
- Year: 2015
- Engine: QuLine
- Primary source: https://doi.org/10.1007/s11032-015-0268-7
- Full-text lead: not asserted
- Identifier: DOI 10.1007/s11032-015-0268-7

## Verified design interpretation

- Population: bread wheat
- Program: line development from the Avalon by Cadenza reference cross
- Decision: line-development method and early marker enrichment
- Primary metric: probability of recovering the defined target genotype
- Horizon: one complete line-development cycle
- Replication semantics: 1000 simulation runs per design

Candidate abstractions:

- `F2_doubled_haploid` — derive doubled haploids from F2 plants
- `recombinant_inbred_lines` — advance recombinant inbred lines through repeated selfing
- `single_seed_descent` — advance lines by single-seed descent
- `marker_enriched_SSD` — apply F2 marker enrichment before single-seed descent

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
