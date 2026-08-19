# Reviewer reference - AlphaSimR_Sabadin2022.case04_tsgpo_update_size

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Atomic decision: `training_update_sample_size`
- Primary endpoint: prediction_accuracy_trajectory; mean true-value/GEBV Pearson correlation across replicates; selection candidates; recurrent cycles 1-20

## Literature answer

- Supported winner set: 768, 1152
- Ranking groups: 768 = 1152 > 384 = 0
- Answer status: QUALITATIVE_NON_SEPARATION
- Interpretation: The supported top set is 768 and 1,152 individuals per cycle.

## Statistical and scientific caveats

- All candidates decline after roughly 8-10 cycles, including the top set.
- Exact trajectory values and a 768-versus-1,152 significance test are unavailable.

## Current capability grade

- Grade B: Training-set-size controls and a three-generation sliding window are already representable, but the fixed GSF2SF4 route depends on the missing reusable within-family F2 selection capability and production qualification.
