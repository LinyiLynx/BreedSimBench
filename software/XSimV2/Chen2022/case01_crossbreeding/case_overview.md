# Case Overview — XSimV2_Chen2022_crossbreeding

- **Publication:** XSim version 2: simulation of modern breeding programs
- **Year:** 2022
- **Simulation software:** XSim version 2
- **Species or population:** animal breeding model
- **Breeding program type:** cohort breeding with multi-trait selection and optional embryo transfer
- **Optimization objective:** Choose a reproductive-technology configuration for producing selected offspring from elite females.
- **Decision variable:** number of transferable embryos and use of embryo transfer
- **Primary metric:** selection-index merit of the next cohort
- **Secondary metrics:** offspring number per elite female; genetic variance; inbreeding
- **Simulation horizon:** cohort generations in the XSimV2 species-specific example
- **Replication:** demonstration simulation; stochastic seed count not standardized in V2
- **Scenario axes:** reproductive technology; embryos per donor; number of selected females
- **DOI:** [10.1093/g3journal/jkac032](https://doi.org/10.1093/g3journal/jkac032)

## Candidate strategies

  - `natural_reproduction` — produce offspring through the baseline mating and litter process
  - `limited_embryo_transfer` — generate a limited number of embryos from selected donor females
  - `intensive_embryo_transfer` — increase embryo production and recipient use for elite donors

## Fixed design carried into model input

  - same founder cohort and selection-index weights
  - XSimV2 mate-select cohort workflow

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
