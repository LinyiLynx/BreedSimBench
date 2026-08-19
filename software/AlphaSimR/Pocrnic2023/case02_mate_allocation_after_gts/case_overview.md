# AlphaSimR_Pocrnic2023.case02_mate_allocation_after_gts

- Publication: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Grade: B
- Atomic question: After genomic truncation selection with 120 sires, does minimizing progeny inbreeding through optimized mate allocation improve terminal genetic gain over random mating when parental contributions remain equal?
- Decision variable: `post_selection_mate_allocation_rule`
- Candidate/domain: random_mating, minimize_progeny_inbreeding
- Primary metric: terminal_genetic_gain; mean across biological simulation replicates; selection candidates in the last evaluation generation; year 30, after the 20-year evaluation period
- Horizon: 10-year shared burn-in followed by 20 years of genomic selection (30 years total).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The population is representable, but production lacks a reusable mate-allocation optimizer that minimizes pairwise coancestry for sex-specific selected parents while preserving equal contributions and the genomic-selection schedule.
