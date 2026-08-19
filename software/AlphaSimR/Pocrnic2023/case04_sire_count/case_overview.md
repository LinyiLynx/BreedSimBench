# AlphaSimR_Pocrnic2023.case04_sire_count

- Publication: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Grade: B
- Atomic question: Under genomic truncation selection with random mating and equal contributions, does selecting 40 or 120 sires maximize terminal genetic gain after the 20-year evaluation period?
- Decision variable: `selected_sire_count`
- Candidate/domain: 40_sires, 120_sires
- Primary metric: terminal_genetic_gain; mean across biological simulation replicates; selection candidates in the last evaluation generation; year 30, after the 20-year evaluation period
- Horizon: 10-year shared burn-in followed by 20 years of GTS evaluation (30 years total).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The trait and genomic prediction are representable, but the generic production path lacks sex-specific parent pools, overlapping layer cohorts and a qualified contribution/mating realization for an exact sire-count decision.
