# Case Overview — QuLine_Wang2007_gene_pyramiding

- **Publication:** Application of Population Genetic Theory and Simulation Models to Efficiently Pyramid Multiple Genes via Marker-Assisted Selection
- **Year:** 2007
- **Simulation software:** QuLine
- **Species or population:** self-pollinating crop model
- **Breeding program type:** marker-assisted pyramiding of multiple target genes
- **Optimization objective:** Choose a crossing and marker-assisted-selection schedule that recovers the complete target gene pyramid efficiently.
- **Decision variable:** cross topology, MAS stage sequence, and per-stage population size
- **Primary metric:** probability of obtaining the complete target genotype
- **Secondary metrics:** minimum population size; number of marker assays; number of generations
- **Simulation horizon:** through fixation of the desired gene pyramid
- **Replication:** probability simulation runs specified in the article
- **Scenario axes:** cross topology; number of target genes; MAS stage; population size
- **DOI:** [10.2135/cropsci2006.05.0341](https://doi.org/10.2135/cropsci2006.05.0341)

## Candidate strategies

  - `single_cross_pyramiding` — combine target genes through a single-cross-derived pathway
  - `backcross_pyramiding` — introgress and combine genes through backcrossing
  - `topcross_pyramiding` — combine intermediate carriers through a topcross
  - `sequential_pyramiding` — assemble subsets of genes before the final combination

## Fixed design carried into model input

  - target genes and marker information fixed within a comparison
  - Mendelian segregation modeled by QuLine

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
