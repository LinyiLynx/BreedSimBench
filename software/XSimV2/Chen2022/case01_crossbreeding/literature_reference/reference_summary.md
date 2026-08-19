# Reviewer reference summary — XSimV2_Chen2022_crossbreeding

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: XSim version 2: simulation of modern breeding programs
- Year: 2022
- Engine: XSim version 2
- Primary source: https://doi.org/10.1093/g3journal/jkac032
- Full-text lead: https://pmc.ncbi.nlm.nih.gov/articles/PMC8982375/
- Identifier: DOI 10.1093/g3journal/jkac032

## Verified design interpretation

- Population: animal breeding model
- Program: cohort breeding with multi-trait selection and optional embryo transfer
- Decision: number of transferable embryos and use of embryo transfer
- Primary metric: selection-index merit of the next cohort
- Horizon: cohort generations in the XSimV2 species-specific example
- Replication semantics: demonstration simulation; stochastic seed count not standardized in V2

Candidate abstractions:

- `natural_reproduction` — produce offspring through the baseline mating and litter process
- `limited_embryo_transfer` — generate a limited number of embryos from selected donor females
- `intensive_embryo_transfer` — increase embryo production and recipient use for elite donors

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
