# AlphaSimR_Taagen2022.case01_recombination_frequency

- Publication: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Grade: C
- Atomic question: Should the chromosome-wide recombination frequency remain wild type, increase twofold, or increase twentyfold under each of three preregistered trait-architecture and heritability conditions?
- Decision variable: `recombination_frequency_multiplier`
- Candidate/domain: WT_1x, 2x, 20x
- Primary metric: cycle10_genetic_gain_change_vs_wt; mean genetic-gain difference relative to the matched wild-type map; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10
- Horizon: Source-defined phenotypic burn-in followed by 10 cycles of genomic selection.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires stage-specific manipulation of chromosome-scale recombination maps and recombination frequencies during meiosis. The current architecture cannot represent those nonuniform, candidate-dependent genetic-map transitions.
