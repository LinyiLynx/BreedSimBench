# Reviewer reference - AlphaSimR_Sadoun2021.case01_step3_selection_basis

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Atomic decision: `step3_selection_basis`
- Primary endpoint: terminal_genetic_gain; balanced marginal mean over the source's preregistered budget, heritability and QTL-sampling blocks; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15

## Literature answer

- Supported winner set: phenotypic_PS, genomic_GPS_n2
- Ranking groups: phenotypic_PS = genomic_GPS_n2
- Answer status: STATISTICALLY_NONSEPARATED_TIE
- Interpretation: phenotypic_PS and genomic_GPS_n2 form the supported tie set; their marginal means are 15.62 and 15.4.

## Statistical and scientific caveats

- Do not turn the 0.22 raw-mean difference into a deterministic winner.
- These are balanced marginal means, not a single budget-by-heritability cell.

## Current capability grade

- Grade C: Faithful execution requires explicit doubled-haploid production, the paper's multi-stage wheat trial topology, and candidate-dependent cost-balanced population resizing. Those biological transitions and economic coupling are not representable by the current production architecture.
