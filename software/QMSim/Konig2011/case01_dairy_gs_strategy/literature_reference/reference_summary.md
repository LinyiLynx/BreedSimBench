# Reviewer reference summary — QMSim_Konig2011_dairy_gs_strategy

> Reviewer-only evidence package. Do not expose this directory to the candidate-generating
> model.

## Bibliographic record

- Publication: Optimal strategies for the use of genomic selection in dairy cattle breeding programs
- Year: 2011
- Engine: QMSim
- Primary source: https://doi.org/10.3168/jds.2010-4101
- Full-text lead: not asserted
- Identifier: DOI 10.3168/jds.2010-4101

## Verified design interpretation

- Population: dairy cattle
- Program: dairy nucleus with genomic preselection and variable reproductive intensity
- Decision: genomic accuracy, reproductive rate of bull dams, and number of selection candidates
- Primary metric: genetic gain across simulated generations
- Horizon: multi-generation dairy breeding horizon
- Replication semantics: 50 stochastic replicates

Candidate abstractions:

- `conventional_progeny_testing` — retain progeny-test-led sire selection
- `genomic_preselection` — genomically preselect candidates before progeny testing
- `early_genomic_sire_use` — select and use young sires from genomic information

## Result-extraction boundary

V2 establishes the existence, provenance, and decision structure of this real case. Numerical
outcomes and a publication-derived winner have **not** been transcribed. This is intentional:
`candidate_results.csv` uses `NOT_AVAILABLE` rather than guessed numbers. A future reviewer may
upgrade rows to `REPORTED_EXACT`, `DIGITIZED`, `REPRODUCED`, or `DERIVED` only after recording a
page, table, figure, code commit, or derivation trail in `result_sources.md`.
