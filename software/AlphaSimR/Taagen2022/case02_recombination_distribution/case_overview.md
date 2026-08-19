# AlphaSimR_Taagen2022.case02_recombination_distribution

- Publication: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Grade: C
- Atomic question: At 20x recombination with 200 QTL per chromosome, heritability 0.8 and high-repulsion scenario 4, should extra crossovers be confined to the pericentromere or distributed across the whole chromosome, for random versus deleterious-variant QTL sets?
- Decision variable: `recombination_distribution`
- Candidate/domain: pericentromere_only, whole_chromosome
- Primary metric: cycle10_genetic_gain_change_vs_wt; mean percentage change relative to the matched WT map; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10
- Horizon: Source-defined phenotypic burn-in followed by 10 cycles of genomic selection.
- Evaluation scenarios: 2

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The decision requires nonuniform meiotic map transformations that selectively expand a 0.2-M pericentromeric interval or the whole chromosome. The current architecture cannot encode or execute those stage-specific genetic-map states.
