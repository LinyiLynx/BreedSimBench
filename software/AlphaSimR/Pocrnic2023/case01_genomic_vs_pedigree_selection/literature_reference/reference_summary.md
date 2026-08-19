# Reviewer reference - AlphaSimR_Pocrnic2023.case01_genomic_vs_pedigree_selection

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Atomic decision: `selection_information_system`
- Primary endpoint: terminal_genetic_gain; mean across biological simulation replicates; 14,040 male and female selection candidates in the last evaluation generation; year 30, after 20 evaluation years following the 10-year burn-in

## Literature answer

- Supported winner set: GTS_ssGBLUP
- Ranking groups: GTS_ssGBLUP > PTS_BLUP
- Answer status: REPORTED_EXACT_SINGLE_WINNER
- Interpretation: GTS_ssGBLUP reaches 20.2 genetic standard deviations versus 14.0 for PTS_BLUP.

## Statistical and scientific caveats

- This is a complete information-and-timing system comparison, not a model-class-only comparison.

## Current capability grade

- Grade B: The quantitative-genetic state is representable, but faithful execution needs reusable sex-specific layer demography, overlapping genomic cohorts, and qualified BLUP/ssGBLUP parent-selection bindings. These are generic production capability gaps rather than a case-specific route.
