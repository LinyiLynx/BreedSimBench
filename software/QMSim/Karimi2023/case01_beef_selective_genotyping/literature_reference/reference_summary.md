# Reviewer reference summary — QMSim_Karimi2023_beef_selective_genotyping

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Selective genotyping to implement genomic selection in beef cattle breeding
- Year: 2023
- Engine: QMSim
- Primary source: https://doi.org/10.3389/fgene.2023.1083106
- Full-text lead: not asserted
- Identifier: DOI 10.3389/fgene.2023.1083106

## Verified design interpretation

- Population: beef cattle
- Program: multi-breed beef population with rotational crossing and selective genotyping
- Decision: individual sampling rule, breed or group quota, and genotyping count
- Primary metric: genomic prediction accuracy
- Horizon: historical burn-in and genomic-selection phase
- Replication semantics: stochastic replicates reported in the article

Candidate abstractions:

- `random_genotyping` — sample candidates randomly across the eligible population
- `phenotypic_extremes` — prioritize animals with extreme phenotypes
- `breed_balanced_sampling` — enforce sampling quotas across breed groups
- `family_balanced_sampling` — enforce pedigree-family representation

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
