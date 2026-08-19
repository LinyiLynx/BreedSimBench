# Case Overview — QMSim_Karimi2023_beef_selective_genotyping

- **Publication:** Selective genotyping to implement genomic selection in beef cattle breeding
- **Year:** 2023
- **Simulation software:** QMSim
- **Species or population:** beef cattle
- **Breeding program type:** multi-breed beef population with rotational crossing and selective genotyping
- **Optimization objective:** Choose a selective-genotyping design that supports accurate genomic selection in a structured beef population.
- **Decision variable:** individual sampling rule, breed or group quota, and genotyping count
- **Primary metric:** genomic prediction accuracy
- **Secondary metrics:** prediction bias; accuracy by breed group; reference-population diversity
- **Simulation horizon:** historical burn-in and genomic-selection phase
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** sampling rule; genotyping count; breed composition
- **DOI:** [10.3389/fgene.2023.1083106](https://doi.org/10.3389/fgene.2023.1083106)

## Candidate strategies

  - `random_genotyping` — sample candidates randomly across the eligible population
  - `phenotypic_extremes` — prioritize animals with extreme phenotypes
  - `breed_balanced_sampling` — enforce sampling quotas across breed groups
  - `family_balanced_sampling` — enforce pedigree-family representation

## Fixed design carried into model input

  - multi-breed rotational population structure
  - consistent marker density and prediction method

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
