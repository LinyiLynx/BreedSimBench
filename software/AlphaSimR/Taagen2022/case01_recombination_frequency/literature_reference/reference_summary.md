# Reviewer reference - AlphaSimR_Taagen2022.case01_recombination_frequency

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: If it ain't broke, don't fix it: evaluating the effect of increased recombination on response to selection for wheat breeding
- DOI: 10.1093/g3journal/jkac291
- Atomic decision: `recombination_frequency_multiplier`
- Primary endpoint: cycle10_genetic_gain_change_vs_wt; mean genetic-gain difference relative to the matched wild-type map; wheat doubled-haploid genomic-selection population; genomic-selection cycle 10

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: 20x wins in the high-heritability polygenic benefit condition; WT, 2x and 20x are statistically tied in both no-benefit robustness blocks.

## Statistical and scientific caveats

- A global single winner would be wrong because the supported answer changes from 20x to a three-way non-separation under the robustness conditions.
- The 3.6% low-heritability marginal value is not a candidate-specific result.

## Current capability grade

- Grade C: Faithful execution requires stage-specific manipulation of chromosome-scale recombination maps and recombination frequencies during meiosis. The current architecture cannot represent those nonuniform, candidate-dependent genetic-map transitions.

## Scenario-specific adjudication

### `polygenic_h2_0p8` - Polygenic trait, heritability 0.8, high repulsion

- Supported winner set: 20x
- Ranking groups: 20x > 2x > WT_1x
- Answer status: REPORTED_SINGLE_WINNER
- Interpretation: Twentyfold recombination has the greatest cycle-10 genetic gain.
- Fixed conditions:
  - Simulate 200 random QTL per chromosome.
  - Set trait heritability to 0.8.
  - Use high-repulsion starting scenario 4.
  - Use the causal-variant relationship matrix and chromosome-wide map.
- Caveats:
  - The exact 2x percentage is not reported in the main text; only its source-supported ordering is retained.

### `polygenic_h2_0p2` - Polygenic trait, heritability 0.2, high repulsion

- Supported winner set: WT_1x, 2x, 20x
- Ranking groups: WT_1x = 2x = 20x
- Answer status: STATISTICALLY_NONSEPARATED_TIE
- Interpretation: Increased recombination does not significantly improve genetic gain over WT in the low-heritability polygenic block.
- Fixed conditions:
  - Simulate 200 random QTL per chromosome.
  - Set trait heritability to 0.2.
  - Use high-repulsion starting scenario 4.
  - Use the causal-variant relationship matrix and chromosome-wide map.
- Caveats:
  - The reported 3.6% low-heritability marginal effect is not a candidate-specific advantage and is not assigned to any frequency level.

### `oligogenic_h2_0p8` - Oligogenic trait, heritability 0.8, high repulsion

- Supported winner set: WT_1x, 2x, 20x
- Ranking groups: WT_1x = 2x = 20x
- Answer status: STATISTICALLY_NONSEPARATED_TIE
- Interpretation: No recombination multiplier significantly improves genetic gain for the oligogenic trait.
- Fixed conditions:
  - Simulate 2 random QTL per chromosome.
  - Set trait heritability to 0.8.
  - Use high-repulsion starting scenario 4.
  - Use the causal-variant relationship matrix and chromosome-wide map.
- Caveats:
  - The source reports no response advantage from increased recombination across oligogenic settings.
