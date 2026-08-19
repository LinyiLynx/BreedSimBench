# Reviewer reference summary — POPSIM_Bouffier2019_pedigree_recovery

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Evaluation of forest tree breeding strategies based on partial pedigree reconstruction through simulations: Pinus pinaster and Eucalyptus nitens as case studies
- Year: 2019
- Engine: POPSIM
- Primary source: https://doi.org/10.1139/cjfr-2019-0145
- Full-text lead: not asserted
- Identifier: DOI 10.1139/cjfr-2019-0145

## Verified design interpretation

- Population: maritime pine and Eucalyptus nitens
- Program: forest-tree recurrent breeding with controlled, polymix, or open pollination
- Decision: mating design, use of partial paternity reconstruction, and diversity constraint
- Primary metric: cumulative genetic gain
- Horizon: 5 recurrent cycles
- Replication semantics: 100 stochastic replicates

Candidate abstractions:

- `controlled_double_pair` — use controlled pair mating with known pedigree
- `optimal_contribution_controlled` — apply optimal contribution with controlled crosses
- `polymix_partial_pedigree` — use polymix mating and reconstruct part of the paternal pedigree
- `open_pollinated_partial_pedigree` — use open pollination with partial pedigree reconstruction

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
