# Case Overview — ZPLANplus_Sitzenstock2013_layer_gs

- **Publication:** Efficiency of genomic selection in an established commercial layer breeding program
- **Year:** 2013
- **Simulation software:** ZPLAN+
- **Species or population:** laying hens
- **Breeding program type:** commercial four-line layer breeding with optional genomic selection
- **Optimization objective:** Choose how genomic selection should be integrated into an established layer program.
- **Decision variable:** genomic-selection insertion point, calibration size, and number of genotyped candidates
- **Primary metric:** discounted profit over the evaluation horizon
- **Secondary metrics:** annual genetic gain; generation interval; genotyping cost
- **Simulation horizon:** 10 years
- **Replication:** deterministic ZPLAN+ calculation
- **Scenario axes:** selection pathway; calibration-population size; number genotyped
- **DOI:** [10.1186/1297-9686-45-29](https://doi.org/10.1186/1297-9686-45-29)

## Candidate strategies

  - `conventional_four_line` — retain the established phenotypic and sib-testing program
  - `genomic_add_on` — add genomic information to the existing later-stage pathway
  - `early_genomic_selection` — use genomic selection to make earlier selection decisions

## Fixed design carried into model input

  - established four-line commercial structure
  - same trait objective and discount basis

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
