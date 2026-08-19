# Case Overview — POPSIM_Bouffier2019_pedigree_recovery

- **Publication:** Evaluation of forest tree breeding strategies based on partial pedigree reconstruction through simulations: Pinus pinaster and Eucalyptus nitens as case studies
- **Year:** 2019
- **Simulation software:** POPSIM
- **Species or population:** maritime pine and Eucalyptus nitens
- **Breeding program type:** forest-tree recurrent breeding with controlled, polymix, or open pollination
- **Optimization objective:** Choose a mating and pedigree-recovery strategy that balances gain, cost, and diversity.
- **Decision variable:** mating design, use of partial paternity reconstruction, and diversity constraint
- **Primary metric:** cumulative genetic gain
- **Secondary metrics:** effective population size; coancestry; mating and genotyping cost
- **Simulation horizon:** 5 recurrent cycles
- **Replication:** 100 stochastic replicates
- **Scenario axes:** species; mating design; pedigree recovery rate; diversity constraint
- **DOI:** [10.1139/cjfr-2019-0145](https://doi.org/10.1139/cjfr-2019-0145)

## Candidate strategies

  - `controlled_double_pair` — use controlled pair mating with known pedigree
  - `optimal_contribution_controlled` — apply optimal contribution with controlled crosses
  - `polymix_partial_pedigree` — use polymix mating and reconstruct part of the paternal pedigree
  - `open_pollinated_partial_pedigree` — use open pollination with partial pedigree reconstruction

## Fixed design carried into model input

  - common base population within species
  - matched selection intensity and cycle count

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
