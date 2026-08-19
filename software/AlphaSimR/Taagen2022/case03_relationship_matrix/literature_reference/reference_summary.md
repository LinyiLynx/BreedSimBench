# Reviewer reference - AlphaSimR_Taagen2022.case03_relationship_matrix

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Atomic decision: `genomic_relationship_matrix_source`
- Primary endpoint: marginal_cycle10_genetic_gain; marginal mean across the source's matched map-type and QTL-definition blocks; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10

## Literature answer

- Supported winner set: CV_causal_variants
- Ranking groups: CV_causal_variants > GW_markers
- Answer status: REPORTED_SINGLE_WINNER
- Interpretation: CV_causal_variants is the source-supported winner for marginal cycle-10 genetic gain.

## Statistical and scientific caveats

- The source reports a 19% relative deficit for GW but does not provide both raw marginal genetic-gain means; normalized 81/100 values are therefore not used as endpoint observations.
- The causal-variant treatment assumes causal genotypes are available and is not a deployable marker-panel design.

## Current capability grade

- Grade C: The causal-variant relationship candidate is built directly from QTL genotypes, while the comparison also depends on dynamically altered recombination maps. The current architecture cannot represent either the causal-genotype relationship matrix or the stage-specific map changes faithfully.
