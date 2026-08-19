# Case Overview — AlphaSimR_Muleta2019_sorghum_gs

- **Publication:** Optimizing Genomic Selection for a Sorghum Breeding Program in Haiti: A Simulation Study
- **Year:** 2019
- **Simulation software:** AlphaSimR
- **Species or population:** sorghum
- **Breeding program type:** recurrent population improvement embedded in the Chibas sorghum breeding program
- **Optimization objective:** Select a genomic-selection implementation pathway that improves genetic gain per unit time for the target sorghum program.
- **Decision variable:** training-population design, genomic-selection insertion point, and cycle configuration
- **Primary metric:** rate of genetic gain
- **Secondary metrics:** prediction accuracy; cycle time; genetic variance retained
- **Simulation horizon:** multi-cycle breeding horizon used in the publication
- **Replication:** 100 stochastic replicates
- **Scenario axes:** selection pathway; training population configuration; cycle duration
- **DOI:** [10.1534/g3.118.200932](https://doi.org/10.1534/g3.118.200932)

## Candidate strategies

  - `phenotypic_recurrent_selection` — continue the phenotype-led recurrent-selection pathway
  - `genomic_parent_selection` — use genomic predictions to select parents within the existing program
  - `rapid_genomic_recycling` — recycle parents through a shortened genomic-selection cycle

## Fixed design carried into model input

  - program-specific Chibas breeding structure
  - common founder and trait assumptions within each comparison

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
