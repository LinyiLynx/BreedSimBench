# AlphaSimR_Sabadin2022.case03_training_set_update_policy

- Publication: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Grade: B
- Atomic question: For GSF2SF4 with 48 parents, which training-set update policy best maintains genomic prediction accuracy over 20 recurrent cycles?
- Decision variable: `training_set_update_policy`
- Candidate/domain: TSC0, TSCN, TSALL, TSGPO
- Primary metric: prediction_accuracy_trajectory; mean true-value/GEBV Pearson correlation across replicates; selection candidates; recurrent cycles 1-20
- Horizon: Twenty-year burn-in followed by 20 recurrent GSF2SF4 cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Current training-update capabilities already cover static, current-cycle, cumulative and sliding-window policies, but the fixed GSF2SF4 breeding route still lacks a qualified within-family F2 selection package. The full case is therefore B until that reusable capability is added.
