# Reviewer reference - AlphaSimR_Sabadin2022.case03_training_set_update_policy

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Atomic decision: `training_set_update_policy`
- Primary endpoint: prediction_accuracy_trajectory; mean true-value/GEBV Pearson correlation across replicates; selection candidates; recurrent cycles 1-20

## Literature answer

- Supported winner set: TSCN, TSALL, TSGPO
- Ranking groups: TSCN = TSALL = TSGPO > TSC0
- Answer status: QUALITATIVE_NON_SEPARATION
- Interpretation: TSCN, TSALL and TSGPO are the literature-supported top set; the primary accuracy evidence does not separate them.

## Statistical and scientific caveats

- Operational preference for TSGPO does not establish a unique primary-metric winner.
- TSC0 starts at PA 0.40 in cycle 1 but declines most steeply and becomes negative from cycle 8.

## Current capability grade

- Grade B: Current training-update capabilities already cover static, current-cycle, cumulative and sliding-window policies, but the fixed GSF2SF4 breeding route still lacks a qualified within-family F2 selection package. The full case is therefore B until that reusable capability is added.
