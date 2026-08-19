# Case Overview — QuLine_Wang2005_wheat_parent_selection

- **Publication:** Using computer simulation of the selection process and known gene information to assist in parental selection in wheat quality breeding
- **Year:** 2005
- **Simulation software:** QuLine
- **Species or population:** wheat
- **Breeding program type:** quality breeding through parent choice and multigeneration line selection
- **Optimization objective:** Choose parents and crosses that maximize the chance of recovering the target quality genotype.
- **Decision variable:** parental combination and use of known gene information
- **Primary metric:** probability of recovering the target quality genotype
- **Secondary metrics:** expected breeding value of selected lines; population size required; selection cycles
- **Simulation horizon:** one complete line-development pathway
- **Replication:** simulation runs reported in the article
- **Scenario axes:** parental cross; gene-information use; selection intensity
- **DOI:** [10.1071/AR04285](https://doi.org/10.1071/AR04285)

## Candidate strategies

  - `phenotype_only_parent_choice` — choose parents using phenotype and pedigree without explicit target-gene states
  - `gene_informed_parent_choice` — choose parents using known quality-gene information and simulated segregation
  - `target_genotype_cross_ranking` — rank crosses by simulated probability of recovering the desired multilocus genotype

## Fixed design carried into model input

  - same target genotype across candidate crosses
  - QuLine segregation and selection process

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
