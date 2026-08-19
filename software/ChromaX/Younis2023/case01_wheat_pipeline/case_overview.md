# Case Overview — ChromaX_Younis2023_wheat_pipeline

- **Publication:** ChromaX: a fast and scalable breeding program simulator
- **Year:** 2023
- **Simulation software:** ChromaX
- **Species or population:** wheat
- **Breeding program type:** multistage doubled-haploid wheat testing pipeline
- **Optimization objective:** Choose stage-specific selection and bottleneck settings for a scalable wheat breeding pipeline.
- **Decision variable:** selection information and retention intensity at headrow and yield-trial stages
- **Primary metric:** genetic gain of advanced lines
- **Secondary metrics:** genetic variance; stage throughput; computational runtime
- **Simulation horizon:** repeated DH pipeline cycles
- **Replication:** stochastic replicates in the ChromaX wheat example
- **Scenario axes:** selection information; stage retention intensity; pipeline scale
- **DOI:** [10.1093/bioinformatics/btad691](https://doi.org/10.1093/bioinformatics/btad691)

## Candidate strategies

  - `phenotypic_pipeline` — use phenotype-led selection through headrow and yield trials
  - `early_genomic_screen` — apply genomic screening before preliminary yield trials
  - `stagewise_hybrid_pipeline` — combine early genomic screening with later phenotypic trials

## Fixed design carried into model input

  - DH creation followed by headrow, PYT, AYT, and EYT stages
  - same founder genome per matched design

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
