# AlphaSimR_Sadoun2021.case01_step3_selection_basis

- Publication: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Grade: C
- Atomic question: At relative selection allocation lambda = 0.5 and genotyping cost EUR37, does phenotypic selection or RR-BLUP genomic selection at step 3 produce greater marginal terminal genetic gain under the publication's balanced scenario blocks?
- Decision variable: `step3_selection_basis`
- Candidate/domain: phenotypic_PS, genomic_GPS_n2
- Primary metric: terminal_genetic_gain; balanced marginal mean over the source's preregistered budget, heritability and QTL-sampling blocks; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15
- Horizon: Three five-year breeding cycles (15 years).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires explicit doubled-haploid production, the paper's multi-stage wheat trial topology, and candidate-dependent cost-balanced population resizing. Those biological transitions and economic coupling are not representable by the current production architecture.
