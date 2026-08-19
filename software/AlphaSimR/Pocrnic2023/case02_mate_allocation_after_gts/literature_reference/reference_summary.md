# Reviewer reference - AlphaSimR_Pocrnic2023.case02_mate_allocation_after_gts

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Atomic decision: `post_selection_mate_allocation_rule`
- Primary endpoint: terminal_genetic_gain; mean across biological simulation replicates; selection candidates in the last evaluation generation; year 30, after the 20-year evaluation period

## Literature answer

- Supported winner set: random_mating, minimize_progeny_inbreeding
- Ranking groups: random_mating = minimize_progeny_inbreeding
- Answer status: STATISTICALLY_NONSEPARATED_TIE
- Interpretation: Random mating and progeny-inbreeding-minimizing allocation are tied for the primary endpoint at 20.2.

## Statistical and scientific caveats

- The conversion-efficiency means, 60.9 and 61.3, are secondary and were also not significantly different.

## Current capability grade

- Grade B: The population is representable, but production lacks a reusable mate-allocation optimizer that minimizes pairwise coancestry for sex-specific selected parents while preserving equal contributions and the genomic-selection schedule.
