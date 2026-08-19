# Reviewer reference - AlphaSimR_Lin2016.case01_program_persistency_gain

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Genetic Gain and Inbreeding from Genomic Selection in a Simulated Commercial Breeding Program for Perennial Ryegrass
- DOI: 10.3835/plantgenome2015.06.0046
- Atomic decision: `breeding_program_strategy`
- Primary endpoint: cumulative_genetic_gain; mean cumulative response relative to the Cycle 4 branch checkpoint; selection candidates produced by the complete breeding program; common approximately 20-year post-branch endpoint

## Literature answer

- Supported winner set: proposed_genomic_selection
- Ranking groups: proposed_genomic_selection > conventional_phenotypic
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: The proposed genomic-selection program produces significantly more cumulative genetic gain for persistency than the conventional phenotypic program at the common approximately 20-year horizon.

## Statistical and scientific caveats

- The nearest published genomic-selection endpoint is Cycle 7 at 18 years, whereas conventional Cycle 6 represents 20 years.
- No candidate-specific persistency endpoint was transcribed as an exact numeric value, so the result table records the source-supported qualitative ranking only.

## Current capability grade

- Grade C: Faithful execution requires an open-pollinated perennial forage program with polycross families, four-parent synthetic varieties, clonal rows and miniplots, plus their multi-year phenotypic and genomic feedback. Those biological states and operations are not representable by the current generic production architecture.
