# Reviewer reference - AlphaSimR_Lin2016.case02_program_yield_gain

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Genetic Gain and Inbreeding from Genomic Selection in a Simulated Commercial Breeding Program for Perennial Ryegrass
- DOI: 10.3835/plantgenome2015.06.0046
- Atomic decision: `breeding_program_strategy`
- Primary endpoint: cumulative_genetic_gain; mean cumulative response relative to the Cycle 4 branch checkpoint; selection candidates produced by the complete breeding program; common approximately 20-year post-branch endpoint

## Literature answer

- Supported winner set: proposed_genomic_selection
- Ranking groups: proposed_genomic_selection > conventional_phenotypic
- Answer status: REPORTED_EXACT
- Interpretation: The proposed genomic-selection program produces significantly more cumulative genetic gain for yield; the source's expected-response calculation at approximately 20 years is 2.4 versus 0.4 Cycle 4 genetic standard deviations.

## Statistical and scientific caveats

- The 0.4 and 2.4 values are the publication's expected-response calculation at approximately 20 years, not a transcription of the raw realized endpoint plotted in Figure 3.
- The nearest published genomic-selection endpoint is Cycle 7 at 18 years, whereas conventional Cycle 6 represents 20 years.

## Current capability grade

- Grade C: Faithful execution requires an open-pollinated perennial forage program with polycross families, four-parent synthetic varieties, clonal rows and miniplots, plus their multi-year phenotypic and genomic feedback. Those biological states and operations are not representable by the current generic production architecture.
