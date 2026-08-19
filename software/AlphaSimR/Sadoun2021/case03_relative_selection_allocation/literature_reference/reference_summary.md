# Reviewer reference - AlphaSimR_Sadoun2021.case03_relative_selection_allocation

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Integrating genomic selection and mating optimisation in a winter wheat breeding scheme under a fixed budget
- DOI: 10.20900/cbgg20210008
- Atomic decision: `relative_selection_allocation_lambda`
- Primary endpoint: terminal_genetic_gain; balanced strategy-by-lambda marginal mean; 200 best lines selected at the final step of cycle 3; end of cycle 3, year 15

## Literature answer

- Supported winner set: lambda_0p25, lambda_0p5
- Ranking groups: lambda_0p25 = lambda_0p5 > lambda_0p75
- Answer status: STATISTICAL_TOP_SET_WITH_RAW_MEAN_WINNER
- Interpretation: lambda_0p25 is the raw-mean winner, while lambda_0p25 and lambda_0p5 are the supported top set.

## Statistical and scientific caveats

- The 0.1 raw-mean difference between lambda 0.25 and 0.5 is not promoted to a deterministic statistical winner.

## Current capability grade

- Grade C: Faithful execution requires the doubled-haploid wheat state, stage-specific selection rates and usefulness-criterion cross optimization, with downstream population sizes determined by an economic model. The current architecture cannot express the full state and coupling.
