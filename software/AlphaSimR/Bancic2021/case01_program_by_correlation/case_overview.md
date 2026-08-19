# AlphaSimR_Bancic2021.case01_program_by_correlation

- Publication: Modeling Illustrates That Genomic Selection Provides New Opportunities for Intercrop Breeding
- DOI: 10.3389/fpls.2021.605172
- Grade: C
- Atomic question: For each published monocrop-intercrop genetic-correlation scenario, which of the five complete breeding programs maximizes mean intercrop genetic value at the doubled-haploid stage in year 20 under the medium annual budget?
- Decision variable: `intercrop_breeding_program`
- Candidate/domain: Pheno, Baseline-GS, PYT-GS, DH-GS, Grid-GS
- Primary metric: mean_intercrop_genetic_value; replicate mean; doubled-haploid lines in the DH stage; year 20 of the future breeding phase
- Horizon: 20-year phenotypic burn-in followed by 20 years of future breeding-program comparison.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires coupled populations for two component species, a Cartesian space of intercrop pairs, general and specific intercropping ability, doubled-haploid stages, and multivariate genomic prediction across monocrop and intercrop records. The current architecture cannot represent that joint biological state.
