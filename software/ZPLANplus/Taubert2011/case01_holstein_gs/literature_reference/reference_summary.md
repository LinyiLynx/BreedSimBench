# Reviewer reference summary — ZPLANplus_Taubert2011_holstein_gs

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Comparing conventional and genomic breeding programs with ZPLAN+
- Year: 2011
- Engine: ZPLAN+
- Primary source: https://journal.interbull.org/index.php/ib/article/view/1703
- Full-text lead: https://journal.interbull.org/index.php/ib/article/download/1703/1706/3073
- Identifier: primary publication URL

## Verified design interpretation

- Population: Holstein dairy cattle
- Program: conventional progeny-testing or genomic-selection dairy breeding
- Decision: breeding-program architecture and use of genomic preselection
- Primary metric: discounted profit
- Horizon: ZPLAN+ investment period
- Replication semantics: deterministic gene-flow calculation

Candidate abstractions:

- `conventional_progeny_test` — retain the conventional progeny-testing pathway
- `strict_genomic_program` — replace progeny testing with early genomic selection
- `mixed_genomic_program` — combine genomic preselection with a reduced progeny-test pathway

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
