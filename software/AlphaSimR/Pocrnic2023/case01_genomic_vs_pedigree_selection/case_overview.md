# AlphaSimR_Pocrnic2023.case01_genomic_vs_pedigree_selection

- Publication: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Grade: B
- Atomic question: After a shared 10-year pedigree-selection burn-in, does genomic truncation selection using ssGBLUP or continued pedigree truncation selection using BLUP maximize genetic gain at the end of the 20-year evaluation when 120 sires, random mating and equal contributions are fixed?
- Decision variable: `selection_information_system`
- Candidate/domain: PTS_BLUP, GTS_ssGBLUP
- Primary metric: terminal_genetic_gain; mean across biological simulation replicates; 14,040 male and female selection candidates in the last evaluation generation; year 30, after 20 evaluation years following the 10-year burn-in
- Horizon: 10-year shared burn-in followed by 20 years of strategy evaluation (30 years total).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The quantitative-genetic state is representable, but faithful execution needs reusable sex-specific layer demography, overlapping genomic cohorts, and qualified BLUP/ssGBLUP parent-selection bindings. These are generic production capability gaps rather than a case-specific route.
