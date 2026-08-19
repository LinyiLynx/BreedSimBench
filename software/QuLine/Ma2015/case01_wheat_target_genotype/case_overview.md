# Case Overview — QuLine_Ma2015_wheat_target_genotype

- **Publication:** Using the UK reference population Avalon × Cadenza as a platform to compare breeding strategies in elite Western European bread wheat
- **Year:** 2015
- **Simulation software:** QuLine
- **Species or population:** bread wheat
- **Breeding program type:** line development from the Avalon by Cadenza reference cross
- **Optimization objective:** Choose a line-development strategy that recovers target elite genotypes efficiently.
- **Decision variable:** line-development method and early marker enrichment
- **Primary metric:** probability of recovering the defined target genotype
- **Secondary metrics:** population size; generations; number of marker assays
- **Simulation horizon:** one complete line-development cycle
- **Replication:** 1000 simulation runs per design
- **Scenario axes:** line-development method; F2 marker enrichment; population size
- **DOI:** [10.1007/s11032-015-0268-7](https://doi.org/10.1007/s11032-015-0268-7)

## Candidate strategies

  - `F2_doubled_haploid` — derive doubled haploids from F2 plants
  - `recombinant_inbred_lines` — advance recombinant inbred lines through repeated selfing
  - `single_seed_descent` — advance lines by single-seed descent
  - `marker_enriched_SSD` — apply F2 marker enrichment before single-seed descent

## Fixed design carried into model input

  - Avalon by Cadenza reference population
  - common target genotype

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
