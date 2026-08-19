# AlphaSimR_Lin2016.case01_program_persistency_gain

- Publication: Genetic Gain and Inbreeding from Genomic Selection in a Simulated Commercial Breeding Program for Perennial Ryegrass
- DOI: 10.3835/plantgenome2015.06.0046
- Grade: C
- Atomic question: At the common approximately 20-year post-branch endpoint, which complete breeding program produces the greater cumulative genetic gain for persistency: the published conventional phenotypic program or the published genomic-selection program?
- Decision variable: `breeding_program_strategy`
- Candidate/domain: conventional_phenotypic, proposed_genomic_selection
- Primary metric: cumulative_genetic_gain; mean cumulative response relative to the Cycle 4 branch checkpoint; selection candidates produced by the complete breeding program; common approximately 20-year post-branch endpoint
- Horizon: Four shared conventional cycles followed by an approximately 20-calendar-year paired branch comparison; conventional Cycle 6 is the 20-year endpoint and genomic Cycle 7 at 18 years is the nearest published endpoint.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires an open-pollinated perennial forage program with polycross families, four-parent synthetic varieties, clonal rows and miniplots, plus their multi-year phenotypic and genomic feedback. Those biological states and operations are not representable by the current generic production architecture.
