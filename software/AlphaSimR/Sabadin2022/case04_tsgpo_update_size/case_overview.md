# AlphaSimR_Sabadin2022.case04_tsgpo_update_size

- Publication: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Grade: B
- Atomic question: For GSF2SF4 with 48 parents and TSGPO updating, how many newly sampled training individuals per cycle best maintain prediction accuracy over 20 cycles?
- Decision variable: `training_update_sample_size`
- Candidate/domain: 0, 384, 768, 1152
- Primary metric: prediction_accuracy_trajectory; mean true-value/GEBV Pearson correlation across replicates; selection candidates; recurrent cycles 1-20
- Horizon: Twenty-year burn-in followed by 20 recurrent GSF2SF4 cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Training-set-size controls and a three-generation sliding window are already representable, but the fixed GSF2SF4 route depends on the missing reusable within-family F2 selection capability and production qualification.
