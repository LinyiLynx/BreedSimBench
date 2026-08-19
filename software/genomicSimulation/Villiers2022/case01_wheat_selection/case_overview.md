# Case Overview — genomicSimulation_Villiers2022_wheat_selection

- **Publication:** genomicSimulation: fast R functions for stochastic simulation of breeding programs
- **Year:** 2022
- **Simulation software:** genomicSimulation
- **Species or population:** wheat
- **Breeding program type:** nonoverlapping self-pollinated breeding cycles using real founder genotypes
- **Optimization objective:** Choose between across-population and within-family selection while tracking gain and diversity.
- **Decision variable:** selection scope at the early and later selfing stages
- **Primary metric:** mean genetic breeding value over cycles
- **Secondary metrics:** genetic-value variance; family representation; response trajectory
- **Simulation horizon:** repeated nonoverlapping breeding cycles
- **Replication:** 10 stochastic replicates per condition
- **Scenario axes:** selection scope
- **DOI:** [10.1093/g3journal/jkac216](https://doi.org/10.1093/g3journal/jkac216)

## Candidate strategies

  - `across_all_lines` — select the top fraction across the complete generation
  - `within_family` — apply the same selection fraction independently within each family

## Fixed design carried into model input

  - 50 real founder lines
  - 20% selection after first two selfing steps at 10% heritability
  - 50% later selection at 40% heritability

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
