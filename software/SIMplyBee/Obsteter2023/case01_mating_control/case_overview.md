# Case Overview — SIMplyBee_Obsteter2023_mating_control

- **Publication:** SIMplyBee: an R package to simulate honeybee populations and breeding programs
- **Year:** 2023
- **Simulation software:** SIMplyBee
- **Species or population:** honeybees
- **Breeding program type:** queen selection with polyandry, mating stations, and colony-level phenotypes
- **Optimization objective:** Choose a mating-control and queen-selection design that improves colony merit while maintaining diversity and sex-locus viability.
- **Decision variable:** mating-station drone-source design and timing of queen selection
- **Primary metric:** colony breeding-value response
- **Secondary metrics:** genetic diversity; inbreeding; complementary sex determiner allele diversity
- **Simulation horizon:** multiple honeybee breeding cycles
- **Replication:** stochastic replicates in package case studies
- **Scenario axes:** mating control; drone-source number; queen-selection timing
- **DOI:** [10.1186/s12711-023-00798-y](https://doi.org/10.1186/s12711-023-00798-y)

## Candidate strategies

  - `uncontrolled_mating` — allow queens to mate from the background population
  - `single_source_mating_station` — stock a mating station from one selected drone-producing source
  - `multi_source_mating_station` — use multiple selected drone-producing colonies at the station

## Fixed design carried into model input

  - haplodiploid inheritance and polyandry
  - colony and caste identities retained

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
