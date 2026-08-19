# AlphaSimR_Dubey2024.case04_epr_corr0p3_ic_stage

- Publication: Harnessing monocrop breeding strategies for intercrops
- DOI: 10.3389/fpls.2024.1394413
- Grade: C
- Atomic question: Under the EPR breeding method and monocrop-intercrop genetic correlation 0.3, at which trial stage should intercrop phenotyping begin for each reported heritability scenario to maximize cycle-20 mean intercrop genetic value?
- Decision variable: `intercrop_testing_entry_stage`
- Candidate/domain: PYT, AYT, EYT
- Primary metric: mean_intercrop_genetic_value; mean across 36 combinations and 100 iterations; 36 intercrop combinations evaluated in EYT; breeding cycle 20
- Horizon: 20 recurrent breeding cycles.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires two coupled component-crop populations, explicit intercrop combinations, doubled-haploid or ear/pod-to-row fixation, and stage-specific monocrop/intercrop phenotyping. The current architecture cannot represent those joint biological states and transitions.
