# Case Overview — QMSim_Aguilar2020_genotyped_bulls

- **Publication:** Effect of genotyped bulls with different numbers of phenotyped progenies on quantitative trait loci detection and genomic evaluation in a simulated cattle population
- **Year:** 2020
- **Simulation software:** QMSim
- **Species or population:** cattle
- **Breeding program type:** genomic evaluation supported by genotyped bulls and progeny phenotypes
- **Optimization objective:** Choose how many phenotyped progeny to allocate per genotyped bull for QTL detection and genomic evaluation.
- **Decision variable:** number of phenotyped progeny per genotyped bull
- **Primary metric:** genomic evaluation accuracy
- **Secondary metrics:** QTL detection power; bias; phenotype count
- **Simulation horizon:** historical population plus evaluation generations
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** progeny count per bull; number of genotyped bulls; QTL architecture
- **DOI:** [10.1111/asj.13432](https://doi.org/10.1111/asj.13432)

## Candidate strategies

  - `low_progeny_count` — spread phenotyping across bulls with few progeny per bull
  - `moderate_progeny_count` — use an intermediate number of progeny per bull
  - `high_progeny_count` — concentrate phenotyping on more progeny per genotyped bull

## Fixed design carried into model input

  - common total demographic history
  - same genomic evaluation method within matched scenarios

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
