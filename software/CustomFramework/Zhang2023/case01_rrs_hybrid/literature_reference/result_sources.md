# Result sources (reviewer-only) — CustomFramework_Zhang2023_rrs_hybrid

Maps every headline result used in this case to its exact location in the source.

> Zhang Z, Wang L. *A simulation framework for reciprocal recurrent selection-based hybrid breeding
> under transparent and opaque simulators.* Front. Plant Sci. 2023;14:1174168.
> doi:10.3389/fpls.2023.1174168. PMC10333587. (CC BY 4.0.)

## Headline results → source location

| Result | Source location |
|---|---|
| RRS increases GEBV of A, B, C; hybrid C exceeds parents | Results 3.2; **Figures 4 & 5** (GEBV trajectories) |
| Predictor ranking perfect > Bayesian > phenotypic | Results 3.2; **Figure 6** |
| Transparent simulator shows much greater GEBV growth than opaque | Results 3.2 (Figures 4 vs 5) |
| Computational breeding likely **overestimates** results (transparent pitfall) | Results 3.2 (concluding sentence of the paragraph) |
| Under transparent: SCA advantage limited to phenotypic predictor; GCA benefits phenotypic | Results 3.2 (comparison of Figure 6 columns/rows) |
| Under opaque: **SCA lifts Bayesian predictor toward perfect** | Results 3.2; **Figure 6** |
| Higher H² amplifies gain for Bayesian and phenotypic predictors | Results 3.3; **Figures 7 & 8** |
| H²=0.8 Bayesian/transparent initially leads then overtaken after a few cycles | Results 3.3 (Figure 7) |
| Opaque simulator recommended as more realistic/appropriate | **Conclusions** (Section 4) |
| Even imperfect prediction benefits hybrid breeding (motivates better algorithms) | **Conclusions** (Section 4) |
| Marker-count experimental setting (DESIGN, not result) | **Table 1** |

## Figure inventory (source → disposition)

| Source figure | Content | Disposition |
|---|---|---|
| Figure 1 | RRS workflow schematic (with genomic-selection inset) | **model_input** `input_images/figure_01_rrs_workflow.jpg` (design) |
| Figure 2 | Assumed ground-truth **additive** effects per locus (transparent vs opaque) | **model_input** `input_images/figure_02_assumed_additive_effects.jpg` (simulation-input architecture) |
| Figure 3 | Assumed ground-truth **dominant** effects per locus (transparent vs opaque) | **model_input** `input_images/figure_03_assumed_dominant_effects.jpg` (simulation-input architecture) |
| Figure 4 | GEBV trajectories, experiments 1–12 (**transparent**) — RESULT | **reviewer-only** `result_figures/figure_04_gebv_transparent_exp1-12.jpg` |
| Figure 5 | GEBV trajectories, experiments 13–24 (**opaque**) — RESULT | **reviewer-only** `result_figures/figure_05_gebv_opaque_exp13-24.jpg` |
| Figure 6 | Genetic gain of hybrid progeny C (predictor comparison) — RESULT | **reviewer-only** `result_figures/figure_06_genetic_gain_childrenC.jpg` |
| Figure 7 | Heritability sensitivity, Bayesian predictor — RESULT | **reviewer-only** `result_figures/figure_07_heritability_sensitivity_bayesian.jpg` |
| Figure 8 | Heritability sensitivity, phenotypic predictor — RESULT | **reviewer-only** `result_figures/figure_08_heritability_sensitivity_phenotypic.jpg` |

## Notes on data / resolution
- **No numeric results table exists** in the paper. All genetic-gain / GEBV outcomes are conveyed as
  figure trajectories; the text gives qualitative rankings and interactions. Accordingly, every
  outcome row in `candidate_results.csv` is `value_status = NOT_AVAILABLE` with a pointer to the
  exact figure/section (mean/sd/se/ci left blank). The single `REPORTED_EXACT` row is the Table 1
  marker-count design setting (1,000 vs 10,000), which is experimental design, not an outcome.
- Figures used in the case are the publisher's high-resolution figure assets (JPEG, `g001`–`g008`),
  taken directly from the open-access supplementary figure set rather than re-rendered.
- Source figure↔number mapping: `g001`=Fig 1, `g002`=Fig 2, … `g008`=Fig 8.
- The two figures whose captions co-occur on printed page 7 (Figs 2 and 3) are the assumed-effect
  architectures; they are correctly separated by the publisher's individual `g002`/`g003` assets.
- Minor: the source uses the "fi" ligature in words like "finally"/"amplified"; excerpts preserve it.
