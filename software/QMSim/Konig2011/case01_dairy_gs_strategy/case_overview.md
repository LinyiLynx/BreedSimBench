# Case Overview — QMSim_Konig2011_dairy_gs_strategy

- **Publication:** Optimal strategies for the use of genomic selection in dairy cattle breeding programs
- **Year:** 2011
- **Simulation software:** QMSim
- **Species or population:** dairy cattle
- **Breeding program type:** dairy nucleus with genomic preselection and variable reproductive intensity
- **Optimization objective:** Choose genomic-selection accuracy and candidate-flow settings that optimize long-term response.
- **Decision variable:** genomic accuracy, reproductive rate of bull dams, and number of selection candidates
- **Primary metric:** genetic gain across simulated generations
- **Secondary metrics:** inbreeding; generation interval; selection accuracy
- **Simulation horizon:** multi-generation dairy breeding horizon
- **Replication:** 50 stochastic replicates
- **Scenario axes:** genomic accuracy; bull-dam reproductive rate; candidate number
- **DOI:** [10.3168/jds.2010-4101](https://doi.org/10.3168/jds.2010-4101)

## Candidate strategies

  - `conventional_progeny_testing` — retain progeny-test-led sire selection
  - `genomic_preselection` — genomically preselect candidates before progeny testing
  - `early_genomic_sire_use` — select and use young sires from genomic information

## Fixed design carried into model input

  - dairy population history generated in QMSim
  - matched trait architecture

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
