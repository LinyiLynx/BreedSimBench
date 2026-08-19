# Reviewer reference - AlphaSimR_Taagen2022.case02_recombination_distribution

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Atomic decision: `recombination_distribution`
- Primary endpoint: cycle10_genetic_gain_change_vs_wt; mean percentage change relative to the matched WT map; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10

## Literature answer

- Supported winner set: whole_chromosome
- Ranking groups: whole_chromosome > pericentromere_only
- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: whole_chromosome is the source-supported winner in both QTL-definition scenarios.

## Statistical and scientific caveats

- The reported 12.2% and 19.2% are chromosome-versus-WT advantages, not direct chromosome-minus-pericentromere differences.
- Pericentromere means are therefore kept qualitative instead of invented.

## Current capability grade

- Grade C: The decision requires nonuniform meiotic map transformations that selectively expand a 0.2-M pericentromeric interval or the whole chromosome. The current architecture cannot encode or execute those stage-specific genetic-map states.

## Scenario-specific adjudication

### `random_qtl` - Randomly sampled QTL

- Supported winner set: whole_chromosome
- Ranking groups: whole_chromosome > pericentromere_only
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Whole-chromosome recombination has the greater mean gain.
- Fixed conditions:
  - Assign 200 QTL per chromosome at random.
  - Use the causal-variant relationship matrix.
  - Fix recombination at 20x, heritability at 0.8 and repulsion at scenario 4.
- Caveats:
  - The whole-chromosome value is reported relative to WT; the exact pericentromere percentage is not stated in the main text.

### `deleterious_variant_qtl` - SnpEff-derived deleterious-variant QTL

- Supported winner set: whole_chromosome
- Ranking groups: whole_chromosome > pericentromere_only
- Answer status: REPORTED_MEAN_SINGLE_WINNER
- Interpretation: Whole-chromosome recombination has the greater mean gain.
- Fixed conditions:
  - Assign 200 QTL per chromosome from the source's deleterious-variant annotation pool.
  - Use the causal-variant relationship matrix.
  - Fix recombination at 20x, heritability at 0.8 and repulsion at scenario 4.
- Caveats:
  - The whole-chromosome value is reported relative to WT; the exact pericentromere percentage is not stated in the main text.
