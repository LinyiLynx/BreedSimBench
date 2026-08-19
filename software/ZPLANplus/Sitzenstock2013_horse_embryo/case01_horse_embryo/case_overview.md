# Case Overview — ZPLANplus_Sitzenstock2013_horse_embryo

- **Publication:** The potential of embryo transfer in a German horse-breeding programme
- **Year:** 2013
- **Simulation software:** ZPLAN+
- **Species or population:** German sport horses
- **Breeding program type:** horse breeding with optional embryo transfer or multiple ovulation and embryo transfer
- **Optimization objective:** Choose a reproductive-technology and mare-selection design that improves genetic and economic return.
- **Decision variable:** embryo-transfer technology and female selection stage
- **Primary metric:** discounted profit
- **Secondary metrics:** genetic gain; generation interval; technology cost
- **Simulation horizon:** ZPLAN+ investment period
- **Replication:** deterministic gene-flow calculation
- **Scenario axes:** reproductive technology; mare selection stage; technology cost
- **DOI:** [10.1111/jbg.12003](https://doi.org/10.1111/jbg.12003)

## Candidate strategies

  - `natural_reproduction` — retain the baseline mare reproduction pathway
  - `embryo_transfer` — use embryo transfer from selected donor mares
  - `MOET` — use multiple ovulation and embryo transfer with intensified donor selection

## Fixed design carried into model input

  - program scale of approximately 13,500 foals
  - consistent breeding objective

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
