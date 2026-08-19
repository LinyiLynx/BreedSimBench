# AlphaSimR_Taagen2022.case03_relationship_matrix

- Publication: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Grade: C
- Atomic question: Under 20x recombination, polygenic high-heritability traits and strong repulsion, should genomic prediction calculate relationships from genome-wide marker genotypes or causal-variant genotypes to maximize marginal cycle-10 genetic gain?
- Decision variable: `genomic_relationship_matrix_source`
- Candidate/domain: GW_markers, CV_causal_variants
- Primary metric: marginal_cycle10_genetic_gain; marginal mean across the source's matched map-type and QTL-definition blocks; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10
- Horizon: Source-defined phenotypic burn-in followed by 10 cycles of genomic selection.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The causal-variant relationship candidate is built directly from QTL genotypes, while the comparison also depends on dynamically altered recombination maps. The current architecture cannot represent either the causal-genotype relationship matrix or the stage-specific map changes faithfully.
