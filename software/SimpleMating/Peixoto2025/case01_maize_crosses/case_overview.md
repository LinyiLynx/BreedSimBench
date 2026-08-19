# Case Overview — SimpleMating_Peixoto2025_maize_crosses

- **Publication:** SimpleMating: R-package for prediction and optimization of breeding crosses using genomic selection
- **Year:** 2025
- **Simulation software:** SimpleMating
- **Species or population:** maize
- **Breeding program type:** genomic parent and cross selection with long-term recurrent simulation
- **Optimization objective:** Choose a cross-selection objective that improves long-term gain while respecting coancestry and parent-use limits.
- **Decision variable:** cross ranking criterion and selected mating set
- **Primary metric:** long-term genetic gain
- **Secondary metrics:** genetic diversity; coancestry; superior progeny frequency
- **Simulation horizon:** multi-cycle recurrent crossing simulation
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** cross criterion; coancestry constraint; parent-use bound
- **DOI:** [10.1002/tpg2.20533](https://doi.org/10.1002/tpg2.20533)

## Candidate strategies

  - `mean_parent_value` — rank crosses by midparent genomic value
  - `usefulness_criterion` — rank crosses by predicted mean plus within-family variation
  - `superior_progeny_probability` — rank by probability or count of progeny exceeding a target
  - `constrained_cross_optimization` — optimize cross values under coancestry and per-parent bounds

## Fixed design carried into model input

  - common founder and genomic prediction inputs
  - same total number of crosses per matched strategy

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
