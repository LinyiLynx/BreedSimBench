# Reviewer reference summary — SimpleMating_Peixoto2025_maize_crosses

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: SimpleMating: R-package for prediction and optimization of breeding crosses using genomic selection
- Year: 2025
- Engine: SimpleMating
- Primary source: https://doi.org/10.1002/tpg2.20533
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC11726409/
- Identifier: DOI 10.1002/tpg2.20533

## Verified design interpretation

- Population: maize
- Program: genomic parent and cross selection with long-term recurrent simulation
- Decision: cross ranking criterion and selected mating set
- Primary metric: long-term genetic gain
- Horizon: multi-cycle recurrent crossing simulation
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `mean_parent_value` — rank crosses by midparent genomic value
- `usefulness_criterion` — rank crosses by predicted mean plus within-family variation
- `superior_progeny_probability` — rank by probability or count of progeny exceeding a target
- `constrained_cross_optimization` — optimize cross values under coancestry and per-parent bounds

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
