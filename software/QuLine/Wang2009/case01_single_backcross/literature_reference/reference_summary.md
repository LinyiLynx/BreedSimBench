# Reviewer reference summary — QuLine_Wang2009_single_backcross

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Investigating the efficiency of the single backcrossing breeding strategy through computer simulation
- Year: 2009
- Engine: QuLine
- Primary source: https://doi.org/10.1007/s00122-008-0929-6
- Full-text lead: not asserted
- Identifier: DOI 10.1007/s00122-008-0929-6

## Verified design interpretation

- Population: self-pollinating crop model
- Program: introgression and line development using a single-backcross design
- Decision: introgression cross design and selection schedule
- Primary metric: frequency of superior target lines recovered
- Horizon: complete introgression and line-development sequence
- Replication semantics: simulation runs reported in the article

Candidate abstractions:

- `pedigree_crossing_baseline` — advance a conventional cross without the designated single backcross
- `single_backcross` — make one backcross to the recurrent parent before line advancement
- `single_backcross_with_markers` — combine the single backcross with marker-assisted selection

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
