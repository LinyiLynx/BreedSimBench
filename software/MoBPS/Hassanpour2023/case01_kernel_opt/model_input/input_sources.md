# Input Sources — MoBPS_Hassanpour2023_kernel_opt (model_input provenance)

Maps each piece of the model_input package to its location in the source paper, and confirms that
NO result/recommendation content was included. Source: Hassanpour A., Geibel J., Simianer H.,
Pook T. (2023). *Optimization of breeding program design through stochastic simulation with kernel
regression.* G3 Genes|Genomes|Genetics 13(12):jkad217. DOI 10.1093/g3journal/jkad217. PMC10700053.
Open access, CC BY.

## Provenance of model_input content

| model_input element | Source location | Notes |
|---|---|---|
| Decision variables x1/x2/x3 (test daughters, test bulls, selected sires) | Methods "Step 1", p3–4 | Definitions verbatim from the paper; non-negative integers. |
| Target function m = g − 50·f (gain − 50·inbreeding) | Methods "Step 2", p3 | Structure and weight (50) stated; g via get.bv(), f via kinship.emp.fast() in MoBPS, after 15 years. |
| Fixed budget 10M € | Methods, p4 | "fixed annual budget of 10M €". |
| Costs 3,000 €/bull, 4,000 €/cow | Methods, p4 | Housing/running costs; economies of scale ignored. |
| Budget coupling (x2, x3 sampled; x1 derived) | Methods "Step 3"/sampling, p4 | "x2 and x3 were drawn from a uniform distribution, and x1 was subsequently calculated based on the budget constraint." |
| Search grid (27×600 → 9×130 → 6×80; 60,000 sampled) | Methods/Results, p4–5 | Reported as method/procedure (grid sizes and sample count), not as the answer. |
| Optimization method (sample → simulate → kernel regression → iterate) | Methods "Step 3–4", p4; Fig. 1 | Nadaraya–Watson kernel smoothing + iterative grid refinement. |
| Simulation horizon 15 years | Methods, p3 | g and f read out after 15 years of breeding. |
| Engine = MoBPS (Pook et al. 2020, 2022) | Throughout | R stochastic breeding-program simulator. |
| Separate selected-sire and selected-cow parent pools | Official Supplementary File S3, `simulation.breeding.program()` | The published script samples `number.selected.bulls` sires independently from a cow pool and passes the two sets separately to `creating.diploid()`. |
| 3000 retained cows from three 3000-cow cohorts | Official Supplementary File S3, `number.selected.cows` and `current.cows` | The executable case scales this 1/3 dam-retention mechanism to 33 of 100 dams; the smaller census is declared fidelity B, not an exact reproduction. |
| Five burn-in generations plus ten breeding generations; 1000 QTL; h² = 0.3 | Supplementary Table S1 and File S3 | Source architecture used for fidelity review. The current finite executable slice uses 15 recurrent genomic cycles and therefore does not claim exact MoBPS/pedigree reproduction. |
| `image_01.png` | Figure 1 (supplementary `jkad217f1.jpg`) | Procedure/workflow diagram (Steps 1–4 + Repeat loop; decision variables x1/x2/x3). Method diagram only; media-checked leak-free (no result values). |

## Leak-avoidance confirmation
The following were DELIBERATELY EXCLUDED from model_input (they live only in
`literature_reference/`):
- The optimal composite parametrization (x1, x2, x3).
- The corner-solution parametrizations and their realized genetic-gain and inbreeding values.
- Any genetic-gain magnitude or inbreeding-coefficient value.
- Figures 2, 3, 4 (kernel-estimated surfaces / contour maps / optimum estimates), which display
  realized g, f, and m values.

## Notes
- Simplified single-cohort "toy" dairy example chosen by the authors to illustrate the framework;
  the decision structure (3 budget-coupled parameters, gain-vs-diversity target) is the substance.
- The weight 50 on the inbreeding penalty is part of the task definition (it fixes the trade-off),
  not a result; it is included in model_input.
- Grid sizes and the 60,000-sample count describe the search procedure and are neutral method
  details (they do not reveal where the optimum is); included in context.
- The exact source script and complete supplement are published in the authors' official Figshare
  record, DOI `10.6084/m9.figshare.21996311.v1`. They are used only for method provenance and
  role-structure validation; result-bearing values remain excluded from `model_input/`.
