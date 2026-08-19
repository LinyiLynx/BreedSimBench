# Case Overview — ZPLANplus_Lopez2016_swine_gs

- **Publication:** Optimization of Swine Breeding Programs Using Genomic Selection with ZPLAN+
- **Year:** 2016
- **Simulation software:** ZPLAN+
- **Species or population:** pigs
- **Breeding program type:** swine nucleus breeding with conventional or genomic-selection architectures
- **Optimization objective:** Choose a genomic-selection architecture that maximizes discounted profit while improving genetic response.
- **Decision variable:** genomic-selection architecture and testing allocation
- **Primary metric:** discounted profit
- **Secondary metrics:** genetic gain; program cost; returns; generation interval
- **Simulation horizon:** ZPLAN+ investment period
- **Replication:** deterministic gene-flow calculation
- **Scenario axes:** program architecture; genotyping allocation; selection stage
- **DOI:** [10.5713/ajas.15.0842](https://doi.org/10.5713/ajas.15.0842)

## Candidate strategies

  - `CS` — conventional selection program
  - `GS1` — first genomic-selection architecture defined in the publication
  - `GS2` — second genomic-selection architecture defined in the publication
  - `GS3` — third genomic-selection architecture defined in the publication

## Fixed design carried into model input

  - common nucleus and multiplier gene flow
  - consistent economic assumptions

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
