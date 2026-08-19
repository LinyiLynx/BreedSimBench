# Reviewer reference summary — ZPLAN_Harder2004_organic_dairy

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Investigations on breeding plans for organic dairy cattle
- Year: 2004
- Engine: ZPLAN
- Primary source: https://doi.org/10.5194/aab-47-129-2004
- Full-text lead: not asserted
- Identifier: DOI 10.5194/aab-47-129-2004

## Verified design interpretation

- Population: dairy cattle
- Program: organic dairy breeding plan with deterministic gene flow and economics
- Decision: population size, selection pathway, and recording plan
- Primary metric: discounted profit from the breeding plan
- Horizon: deterministic investment period defined in ZPLAN
- Replication semantics: deterministic gene-flow calculation

Candidate abstractions:

- `conventional_reference_plan` — use the conventional dairy plan as a reference
- `organic_dedicated_plan` — operate a dedicated breeding plan for organic herds
- `organic_cooperative_plan` — pool organic recording and selection across participating herds

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
