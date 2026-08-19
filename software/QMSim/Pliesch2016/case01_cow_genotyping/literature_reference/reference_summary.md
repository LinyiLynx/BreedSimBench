# Reviewer reference summary — QMSim_Pliesch2016_cow_genotyping

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Systematic genotyping of groups of cows to improve genomic estimated breeding values of selection candidates
- Year: 2016
- Engine: QMSim
- Primary source: https://doi.org/10.1186/s12711-016-0250-9
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC5039940/
- Identifier: DOI 10.1186/s12711-016-0250-9

## Verified design interpretation

- Population: Fleckvieh-like dairy cattle
- Program: dairy genomic evaluation with selective cow genotyping
- Decision: cow-group sampling rule and number of cows genotyped
- Primary metric: genomic prediction accuracy for selection candidates
- Horizon: historical population plus genomic-evaluation generation
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `random_cows` — genotype a random sample of eligible cows
- `bull_dams` — prioritize cows that are dams of selection candidates
- `extreme_phenotypes` — select cows from phenotypic extremes
- `family_balanced` — sample cows using family quotas

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
