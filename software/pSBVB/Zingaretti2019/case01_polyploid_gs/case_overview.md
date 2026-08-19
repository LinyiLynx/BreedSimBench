# Case Overview — pSBVB_Zingaretti2019_polyploid_gs

- **Publication:** pSBVB: A Versatile Simulation Tool To Evaluate Genomic Selection in Polyploid Species
- **Year:** 2019
- **Simulation software:** pSBVB
- **Species or population:** tetraploid potato and octoploid strawberry
- **Breeding program type:** polyploid genomic-selection evaluation
- **Optimization objective:** Choose genomic training and marker settings that provide reliable prediction in polyploid breeding.
- **Decision variable:** training-population size, marker density, and genotype-effect model
- **Primary metric:** genomic prediction accuracy
- **Secondary metrics:** prediction bias; computational demand; accuracy by ploidy
- **Simulation horizon:** training and validation generations in the package case studies
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** species and ploidy; marker density; training size; genetic architecture
- **DOI:** [10.1534/g3.118.200942](https://doi.org/10.1534/g3.118.200942)

## Candidate strategies

  - `low_density_small_training` — use a sparse marker panel and small training set
  - `high_density_small_training` — increase marker density while retaining a small training set
  - `low_density_large_training` — prioritize additional training individuals
  - `high_density_large_training` — combine a dense marker panel with an expanded training set

## Fixed design carried into model input

  - dosage-aware polyploid inheritance
  - same validation population within each factorial comparison

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
