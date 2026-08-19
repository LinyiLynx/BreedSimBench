# Input sources — SLiM_Somo2020_cassava_selfing

All model-input content is drawn from the leak-free (design/setup) portions of:

> Somo M, Jannink J-L. *Incorporating selfing to purge deleterious alleles in a cassava genomic
> selection program.* bioRxiv 2020.04.04.025841 (preprint, posted 2020-04-05).
> doi:10.1101/2020.04.04.025841. Made available under a **CC0** license (US Government work).

## Provenance of each model-input element

| Model-input element | Source location in paper |
|---|---|
| Decision: NoSelf vs Self vs Self+ breeding schemes | Methods "Breeding scheme simulation" and "Simulation scenarios" |
| Self scheme structure (60 parents, 10 S1/parent, 5/family kept, 300 -> 1,000 outbred, best 60) | Methods "Breeding scheme simulation" (standard scheme with selfing) |
| NoSelf scheme (60 parents intermated at random) | Methods "Simulation scenarios" |
| Self+ scheme (S1 family means fed back into training population) | Methods "Simulation scenarios" |
| Main vs purging selection definitions | Methods "Analysis of simulation results" |
| Engine: SLiM founder simulator + BSL R package (Yabe et al. 2017) | Methods "Breeding scheme simulation" |
| Founder genome: mutation rate 1e-7/bp/gen, 12,000 generations, census size 500 | Methods (forward-simulation description) + Table 1 context |
| QTL effect classes 0.04/0.08/0.16/0.30 (S/M/L/XL), weights 4/8/16/30, s/h coefficients | Table 1 (mutation characteristics as a function of gene region) + Analysis section |
| Directional dominance (favorable allele dominant); additive-model contrast | Methods "Breeding scheme simulation" and "Simulation scenarios" |
| Trait, initial variance 1, founder heritability 0.5 | Methods "Breeding scheme simulation" |
| Founder sizes 200/600/1500; markers 1,200/3,600; selection intensity 10%/6% vs 5%/3% | Methods "Simulation scenarios" |
| Five GS cycles; 24 replicates | Methods "Breeding scheme simulation" ("schemes were replicated 24 times") |
| GEBV via ridge regression (Endelman 2011) | Methods "Breeding scheme simulation" |
| Metrics: genetic-value change, favorable-allele freq, deleterious-homozygote freq, inbreeding depression | Methods "Analysis of simulation results" (metric *definitions* only) |
| Cassava-genome context (770 Mbp, 18 chr, ~2,412 cM) | Methods (genome-comparison paragraph) |

## Input images

`model_input/input_images/` is intentionally **empty / omitted for this case**. The source paper
contains **no design or workflow schematic figure**: all seven figures (Figs 1-7) are results
(gain-from-selection curves, allele-frequency trajectories, scheme comparisons, and a
genotypic-value-vs-allele-frequency scatter) and Table 2 is a result. The breeding schemes and the
founder/genome/QTL design are fully specified textually in `context.txt` (including the Table 1
mutation/QTL effect-class parameters, which are a design specification). Reproducing a figure would
therefore reveal outcomes, so no image is placed in the model input. The result figures are retained
reviewer-side in `literature_reference/result_figures/`.

## Leak-avoidance confirmation

The following categories exist in the source and were **deliberately excluded** from the model
input because they reveal the answer; they are retained only in the reviewer-only package
(`literature_reference/`):

- **The ranking of the three schemes** by mean genetic value and the size of the differences among
  NoSelf / Self / Self+.
- **The five-cycle gain pattern** and whether the cycle-1-to-5 gain is statistically significant.
- **The contrast between the directional-dominance and additive gene-action models** (how the
  response pattern differs).
- **The favorable-allele-frequency and deleterious-homozygote-frequency outcomes** across cycles and
  effect classes, and their mechanistic interpretation (effective-population-size / fixation
  argument).
- **The genomic-prediction-accuracy finding** for schemes with vs without a selfing generation.
- **The inbreeding-depression results** (Table 2) and the effects of high selection intensity and
  small founder size.
- **All results figures** (Figs 1-7) and the authors' conclusions.

Only the task framing, the candidate breeding schemes, the founder/genome/QTL-effect design (incl.
the Table 1 mutation parameters), the secondary experimental axes, and the metric *definitions*
appear in the model input. No numeric result, ranking, or recommendation sentence from the source is
present in any model-input file.
