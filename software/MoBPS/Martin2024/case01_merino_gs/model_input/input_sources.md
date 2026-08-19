# Input provenance and leak-avoidance — MoBPS_Martin2024_merino_gs

**Source paper:** Martin R, Pook T, Bennewitz J, Schmid M. "Genomic selection strategies
for the German Merino sheep breeding programme – A simulation study." *Journal of Animal
Breeding and Genetics* (2025) 142:251–262. DOI 10.1111/jbg.12897. CC BY (open access).

## Where each model-input element comes from

| Model-input file / element | Source location in paper | Notes |
|---|---|---|
| Simulation engine (MoBPS v1.11.06; mixBLUP) | Methods 2.1, 2.3; Data availability | Engine + BVE software |
| Real 50K genotypes (785 sheep), 5-gen mating, founders 469 rams / 7,185 ewes | Methods 2.1 | Population setup |
| 10-cycle pedigree-BLUP burn-in; cycle 0 start; 10 evaluated cycles | Methods 2.1, 2.5; Figure 1 | Timeline |
| Cohort sizes (male/female lambs 6,466; new rams 129; new ewes 1,293; old rams 340; old ewes 5,892) | Figure 2 | Structure/counts |
| Selection 2% male lambs / 20% female lambs; phenotyping after selection | Methods 2.3 | Design |
| Two traits (health h2=0.1, production h2=0.3, corr -0.1, 1,000 QTL, TMI equal weight) | Methods 2.2, 2.3 | Trait design |
| 7 scenarios (Ped + 6 ssGBLUP genotyping strategies) | Table 1; Methods 2.4 | Decision space |
| Replication (100 runs gain/accuracy; 20 runs inbreeding); t-tests p<0.05 | Methods 2.5 | Structure |
| image_01.png (simulation timeline) | Figure 1 | Schematic — see below |
| image_02.png (cohort/selection scheme with sizes) | Figure 2 | Schematic — see below |

## image_01.png and image_02.png — why they are leak-free

- **image_01.png** is **Figure 1** of the paper: the simulation-timeline flowchart (real
  genotype input → 5-cycle founder build-up → 10-cycle pedigree-BLUP burn-in → "breeding
  cycle 0" → branch into the pedigree-BLUP reference and the ssGBLUP scenarios → "breeding
  cycle 10: end of simulation"). It contains only workflow steps and cycle counts (5, 10,
  0, 10) and a reference to Table 1. A media output check confirmed **PASS: leak-free,
  structure/timeline only** — no genetic-gain, accuracy, inbreeding, percentage, or
  ranking value.

- **image_02.png** is **Figure 2** of the paper: the schematic of the simulated breeding
  population showing cohorts, selection arrows, mating, and **cohort sizes** (old rams
  340; old ewes 5,892; breeding rams 469; breeding ewes 7,185; new rams 129; new ewes
  1,293; male/female lambs 6,466). A media output check confirmed **PASS: leak-free,
  structure only** — every number is an animal count / cohort size, with no outcome
  values.

Both figures are design/structure illustrations analogous to scheme diagrams and are
safe for the model-input package.

## Note on figure-number mapping (for maintainers)
The publisher supplementary figure files are ordered differently from the paper figure
numbers. Verified by visual inspection: supplementary `g003` = paper Fig. 1 (timeline);
`g001` = paper Fig. 2 (cohort scheme); `g004` = paper Fig. 3 (inbreeding); `g002` =
paper Fig. 4 (heterozygosity). The model-input images use the paper figure numbers
(image_01 = Fig. 1, image_02 = Fig. 2).

## Leak-avoidance confirmation (categories deliberately EXCLUDED from model input)

The following categories appear in the paper but are **withheld** from this package and
kept only in the literature-reference (reviewer) package:

1. **Genetic-gain outcomes** — absolute per-scenario mean true breeding values (Table 2)
   and all relative gain percentages for every scenario/cohort/trait — withheld.
   Reviewer location: `literature_reference/candidate_results.csv`,
   `reference_summary.md` (Table 2).
2. **EBV accuracy outcomes** — all per-scenario accuracy values (Table 3) and
   marginal-accuracy percentages — withheld. Reviewer location: `candidate_results.csv`,
   `reference_summary.md` (Table 3).
3. **Inbreeding and heterozygosity results** — the direction and magnitude of the
   scenario differences (Figures 3 and 4) — withheld. Reviewer location: `result_figures/`
   (figure_03_inbreeding.png, figure_04_heterozygosity.png) and `reference_summary.md`.
4. **Author recommendation / conclusions** — which strategy the authors identify as
   giving the greatest marginal or absolute benefit, and the male-vs-female-side
   comparison conclusions — withheld. Reviewer location: `reference_summary.md`,
   `important_discussion.txt`.
5. **Figures 3 and 4** (data figures) are stored ONLY under
   `literature_reference/result_figures/`, never in `model_input/`.

Only Figures 1 and 2 (schematics) and the structural/design description of the programme
and its candidate strategies are provided to the model.
