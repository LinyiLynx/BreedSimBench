# Input sources — CustomFramework_Zhang2023_rrs_hybrid

All model-input content is drawn from the leak-free (design/setup) portions of:

> Zhang Z, Wang L. *A simulation framework for reciprocal recurrent selection-based hybrid breeding
> under transparent and opaque simulators.* Front. Plant Sci. 2023;14:1174168.
> doi:10.3389/fpls.2023.1174168. (Open access, CC BY 4.0.)

> **Engine note.** The queue label originally read "simuPOP"; this is incorrect. The paper does not
> use simuPOP (0 mentions). The authors built their **own unnamed modular simulation framework** and
> coded it themselves; there is no third-party engine and no released tool name. The case is
> therefore filed under the engine bucket **CustomFramework**.

## Provenance of each model-input element

| Model-input element | Source location in paper |
|---|---|
| Decision: predictor x mating strategy x GCA/SCA combination | Results 3.2 ("three predictors … two mating strategies … two genomic selections") |
| Predictors: perfect / phenotypic / Bayesian (BayesA, BGLR) | Methods (predictor definitions; BayesA/BGLR); Results 3.2 |
| Mating strategies: adjacent / complementary | Methods (mating definitions) |
| GCA / SCA combining-ability criteria (means vs maxima of cross GEBV matrix) | Methods (GCA/SCA definitions, Eqs. 18-20) |
| Transparent vs opaque simulator concept | Introduction; Methods (definitions; Amini et al. 2021, Gaynor et al. 2021 as prior art) |
| Marker counts: transparent 1,000 (both); opaque 10,000 phenotyping / 1,000 decision | Table 1 (experiment setting) |
| Founder data: 369 maize inbred lines, large SNP panel, NAM recombination map | Methods (data description) |
| RRS steps 1-4; 200 individuals; pools A/B; top-100 hybrid C; T = 6 cycles | Methods "Each simulation consists of the following steps" |
| 24 experiments = all combinations of simulator x predictor x mating x GCA/SCA | Methods ("We designed 24 experiments"; Table 2 layout) |
| 100 replicates per experiment | Methods ("Each experiment was repeated 100 times") |
| Heritability sensitivity H2 in {0.2, 0.5, 0.8} on experiments 5-12 and 17-24 | Results 3.3 (sensitivity analysis) |
| Assumed ground-truth additive / dominant effect architectures | Figures 2 and 3 (design/setup) |
| RRS workflow | Figure 1 (design schematic) |

## Input images

`model_input/input_images/` contains three figures that depict ONLY the program design / simulation
setup and contain NO strategy-comparison results:

- `figure_01_rrs_workflow.jpg` — source **Figure 1**: the RRS workflow (heterotic separation ->
  intra-population breeding -> test cross / hybrid selection -> mating/cross -> new pools -> repeat;
  with an inset genomic-selection loop). Pure design schematic.
- `figure_02_assumed_additive_effects.jpg` — source **Figure 2**: the ASSUMED ground-truth
  additive-effect architecture per locus for the transparent (~1,000 loci) and opaque (~10,000 loci)
  simulators. This is a simulation-input specification (the genome's effect structure), not a result.
- `figure_03_assumed_dominant_effects.jpg` — source **Figure 3**: the ASSUMED ground-truth
  dominant-effect architecture (positive/negative) for the two simulators. Simulation-input
  specification, not a result.

Figures 2 and 3 describe the assumed genetic architecture the framework simulates (analogous to a
QTL / effect-size specification); they are inputs to the simulation, not outcomes of any
strategy comparison, so they are legitimate model-input material.

## Leak-avoidance confirmation

The following categories exist in the source and were **deliberately excluded** from the model
input because they reveal the answer; they are retained only in the reviewer-only package
(`literature_reference/`):

- **The ranking of the three predictors** and the size of their genetic-gain differences.
- **The GCA-vs-SCA and adjacent-vs-complementary comparison outcomes**, including the predictor x
  criterion interactions.
- **The transparent-vs-opaque comparison outcome** (the relative genetic gain of the two simulator
  regimes and the authors' methodological conclusion drawn from it).
- **The heritability-sensitivity results** (how genetic gain changes with H2).
- **All results figures** (source Figures 4-8: GEBV trajectories, genetic-gain curves, sensitivity
  plots) and the authors' conclusions.

Only the task framing, the candidate decision-making factors, the founder/genome/effect-architecture
setup (incl. the three design/setup schematics), the RRS program structure, the experimental layout,
and the metric *definitions* appear in the model input. No numeric result, ranking, or recommendation
sentence from the source is present in any model-input file.
