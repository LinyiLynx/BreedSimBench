# Case Overview — SelAction_Pszczola2012_genomic_records

- **Publication:** Response to genomic selection: The Bulmer effect and the potential of genomic selection when the number of phenotypic records is limiting
- **Year:** 2012
- **Simulation software:** SelAction
- **Species or population:** dairy-cattle-like population model
- **Breeding program type:** conventional or genomic selection with a limited phenotyping stream
- **Optimization objective:** Allocate limited phenotypic records and choose a selection system while accounting for the Bulmer effect.
- **Decision variable:** selection system and number of phenotypic records supporting genomic prediction
- **Primary metric:** equilibrium response to selection
- **Secondary metrics:** prediction accuracy; Bulmer reduction in variance; phenotyping requirement
- **Simulation horizon:** equilibrium and repeated-generation deterministic evaluation
- **Replication:** deterministic SelAction calculations
- **Scenario axes:** selection system; phenotypic-record count; reference-population size
- **DOI:** [10.1186/1297-9686-44-26](https://doi.org/10.1186/1297-9686-44-26)

## Candidate strategies

  - `conventional_selection` — select using traditional pedigree and phenotype information
  - `genomic_selection_small_reference` — use genomic selection with a restricted reference population
  - `genomic_selection_expanded_reference` — allocate more phenotypic records to genomic model training

## Fixed design carried into model input

  - common genetic parameters
  - explicit Bulmer-effect adjustment

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
