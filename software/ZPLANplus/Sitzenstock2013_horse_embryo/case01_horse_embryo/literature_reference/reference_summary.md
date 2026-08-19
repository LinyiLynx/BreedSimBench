# Reviewer reference summary — ZPLANplus_Sitzenstock2013_horse_embryo

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: The potential of embryo transfer in a German horse-breeding programme
- Year: 2013
- Engine: ZPLAN+
- Primary source: https://doi.org/10.1111/jbg.12003
- Full-text lead: not asserted
- Identifier: DOI 10.1111/jbg.12003

## Verified design interpretation

- Population: German sport horses
- Program: horse breeding with optional embryo transfer or multiple ovulation and embryo transfer
- Decision: embryo-transfer technology and female selection stage
- Primary metric: discounted profit
- Horizon: ZPLAN+ investment period
- Replication semantics: deterministic gene-flow calculation

Candidate abstractions:

- `natural_reproduction` — retain the baseline mare reproduction pathway
- `embryo_transfer` — use embryo transfer from selected donor mares
- `MOET` — use multiple ovulation and embryo transfer with intensified donor selection

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
