# Reviewer reference - AlphaSimR_Bancic2021.case01_program_by_correlation

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Modeling Illustrates That Genomic Selection Provides New Opportunities for Intercrop Breeding
- DOI: 10.3389/fpls.2021.605172
- Atomic decision: `intercrop_breeding_program`
- Primary endpoint: mean_intercrop_genetic_value; replicate mean; doubled-haploid lines in the DH stage; year 20 of the future breeding phase

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The winner changes with correlation: Grid-GS at 0.4 and DH-GS at 0.7 or 0.9.

## Statistical and scientific caveats

- Exact candidate-specific year-20 endpoint means were not transcribed from Figure 3; the table records source-supported qualitative conclusions.

## Current capability grade

- Grade C: Faithful execution requires coupled populations for two component species, a Cartesian space of intercrop pairs, general and specific intercropping ability, doubled-haploid stages, and multivariate genomic prediction across monocrop and intercrop records. The current architecture cannot represent that joint biological state.

## Scenario-specific adjudication

### `corr_0p4` - monocrop-intercrop genetic correlation 0.4

- Supported winner set: Grid-GS
- Ranking groups: Grid-GS > DH-GS > PYT-GS > Baseline-GS > Pheno
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Grid-GS is the supported winner at low correlation.
- Fixed conditions:
  - Fix the genetic correlation between monocrop and intercrop grain yield at 0.4.
- Caveats:
  - Author-reported 1.2-fold and 2.3-fold comparisons are approximate ratios, not endpoint means.

### `corr_0p7` - monocrop-intercrop genetic correlation 0.7

- Supported winner set: DH-GS
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: DH-GS is the supported winner at medium correlation.
- Fixed conditions:
  - Fix the genetic correlation between monocrop and intercrop grain yield at 0.7.
- Caveats:
  - The paper does not state a complete strict ordering of all five programs at correlation 0.7 in text.

### `corr_0p9` - monocrop-intercrop genetic correlation 0.9

- Supported winner set: DH-GS
- Ranking groups: DH-GS > PYT-GS > Baseline-GS > Grid-GS > Pheno
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: DH-GS is the supported winner at high correlation.
- Fixed conditions:
  - Fix the genetic correlation between monocrop and intercrop grain yield at 0.9.
- Caveats:
  - Author-reported 1.3-fold and 2.5-fold comparisons are approximate ratios, not endpoint means.
