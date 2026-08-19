# Input sources — QMSim_Zhao2024_selection_mating (Part A / model input)

This file documents where every piece of information in the model-input package
(`prompt.txt`, `context.txt`, `optimization_task.json`) was taken from in the source
article, and confirms that no result, ranking, or recommendation was leaked into the
model-input package.

## Source article

- Zhao Q, Liu H, Zhang Q, Qadri QR, Pan Y, Su G, Li P, Huang R. "Optimal Combination of
  Different Selection and Mating Strategies on Exploiting Genetic Diversity and Genetic
  Gain in Small Pig Conservation Populations."
- Journal of Animal Breeding and Genetics, 2025; 142(4): 444-453.
- DOI: 10.1111/jbg.12917 · PMID: 39692266 · PMCID: PMC12149481.
- License: CC BY-NC (open access, non-commercial reuse with attribution).
- Full text (10 pp) read from `source/paper.pdf`.

## Provenance of model-input content

| Model-input element | Source location in article | Notes |
|---|---|---|
| Species, conservation setting, breeding goal | Abstract; Introduction | Small-scale local/indigenous pig conservation population. |
| Simulation engine (QMSim v1.10) and EVA for OCS | Materials & Methods, "Simulation" / "Optimal contribution selection" | Engine and contribution-optimisation program named. |
| Historical population (2000 gens, size 200, last gen 100M/100F) | Materials & Methods, "Population structure" | Structural parameters only. |
| Base population (12 sires, 120 dams, litter 5) | Materials & Methods, "Population structure" | Structural parameters only. |
| Recent population (20 generations, 100 replicates, h2=0.2, phenotypic var=1) | Materials & Methods, "Population structure" / "Trait" | Design parameters only. |
| Mating/reproduction rules (non-OCS: 12 males x 10 females; OCS: sires 0-120 dams, dams single mating, 5 offspring) | Materials & Methods, "Mating design" / "Optimal contribution selection" | Structural design only. |
| Genome parameters (18 chr x 100 cM; 2000 markers/chr; 20 QTL/chr; gamma shape 1.48; mutation 0.00025; MAF thresholds; 100 IBD loci/chr; start freq 0) | Materials & Methods, "Genome" | Simulation set-up only. |
| Trait (single additive, h2=0.2, var=1) | Materials & Methods, "Trait" | Simulation set-up only. |
| 11 selection methods — definitions | Materials & Methods, "Selection methods" (+ Table 1 / Table 2 labels) | Method definitions reproduced; no outcomes. |
| 3 mating strategies — definitions (Random, MCPed, MCmarker; simulated annealing for MC) | Materials & Methods, "Mating strategies" | Method definitions reproduced; no outcomes. |
| OCS penalty weights omega = 1..100, reported at p10 | Materials & Methods, "Optimal contribution selection" | Design parameter only. |
| Metric definitions (delta G, delta F, He, Ho, Ae, M01/M05, additive variance, common ancestors) | Materials & Methods, "Statistics" / "Measured variables" | Definitions only; no metric values. |
| Fully crossed 11 x 3 = 33 scenario design | Materials & Methods (design) | Count derived from named factors. |

## Input images

None. No figure was included in the model-input package. All figures in the article are
result figures (rates of gain/inbreeding, additive variance, common ancestors, diversity
metrics and their trends over generations) and are therefore reserved for the reviewer
(Part B) package only. No schematic/timeline figure suitable for model input exists in
this article.

## Leak-avoidance confirmation

The model-input package was written to contain ONLY the task framing, the population/
genome/mating design, and the definitions of the candidate methods and metrics. The
following CATEGORIES of information were deliberately EXCLUDED from Part A and appear
only in the reviewer package (Part B). They are named here by category only — no values,
directions, rankings, or recommendation text are reproduced in this file:

- Rate-of-genetic-gain (delta G) values for any selection x mating combination.
- Rate-of-inbreeding (delta F) values for any selection x mating combination.
- Relative or absolute changes in delta G / delta F when switching mating strategy.
- Genetic-diversity outcome values (expected/observed heterozygosity, effective allele
  number, polymorphic-loci proportions) for any combination.
- Additive-genetic-variance and number-of-common-ancestors outcomes for any combination.
- Any statement of which selection method, which mating strategy, or which combination
  was best for any objective (gain, inbreeding, diversity, or overall balance).
- The authors' overall recommended "best-balance" combination and their conclusions on
  when the mating strategy matters most.

These excluded categories are exactly what the AI4B agent is asked to reason toward in
`prompt.txt`; providing them would leak the answer.
