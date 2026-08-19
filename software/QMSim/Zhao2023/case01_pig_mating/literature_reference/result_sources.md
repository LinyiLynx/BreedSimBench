# Result sources — QMSim_Zhao2023_pig_mating (REVIEWER ONLY)

Maps each headline result to its exact location in the source article
(Zhao et al. 2023, J Anim Sci Biotechnol 14:87; DOI 10.1186/s40104-023-00872-x; PDF = source/paper.pdf, 14 pp).

## Headline result -> location
| Result | Location |
|---|---|
| Per-scheme, per-heritability rate of genetic gain (dG) and rate of inbreeding (dF), simulation | Table 2 (p8) |
| Empirical Large White population: mean GEBV and mean pedigree inbreeding F_ped per scheme | Table 3 (p11) |
| GM 0.2%-6.2% more dG than random; 4.5%-10.8% more than negative assortative (simulation, h2=0.1 text) | Results, p8 (text) referencing Table 2 |
| GM dF 38.3%-170.8% lower than positive assortative; GM_*_Inb 14.8%-29.2% lower than random (h2=0.5 text) | Results, p11 (text) referencing Table 2 |
| GM_GROH_Gain highest per-generation gain at h2=0.1 (9.296); +2.7% vs P_ASSORT, +2.8% vs GM_G_Gain | Results, p8 (text) + Table 2 |
| Positive assortative mating largest dF at all heritabilities | Discussion, p11-12 (text) + Table 2 |
| GM better than traditional; ROH-based GM gives max genetic gain (conclusion) | Conclusion, p12-13 (text) |
| Genetic-trend + F_ped trajectories over 5 generations, per heritability | Fig. 3 (h2=0.1), Fig. 4 (h2=0.3), Fig. 5 (h2=0.5) |
| GM optimal-solution (gain vs inbreeding) frontier | Fig. 2 |

## Figure inventory (this package)
Extracted from the article's web-resolution figure JPGs (source/supplementary/*.jpg).

Reviewer-only (result figures) in literature_reference/result_figures/:
- figure_02_gm_optimal_frontier.png  = paper Fig. 2 "The optimal solution for genomic mating"
  (scatter of Gain vs Inbreeding for one GM run; a Pareto-style frontier of feasible matings).
- figure_03_trend_h2_0.1.png         = paper Fig. 3 (genetic trend A + pedigree inbreeding B, h2=0.1, 7 schemes).
- figure_04_trend_h2_0.3.png         = paper Fig. 4 (genetic trend A + pedigree inbreeding B, h2=0.3, 7 schemes).
- figure_05_trend_h2_0.5.png         = paper Fig. 5 (genetic trend A + pedigree inbreeding B, h2=0.5, 7 schemes).

Placed in model_input (design-only, leak-free):
- image_01_breeding_scheme.png       = paper Fig. 1 "Technical schematic of the simulation study"
  (workflow only: simulate base population -> candidate parents -> optimal-solution mate
  allocation -> mating list -> simulate progeny -> compare schemes; looped over five
  generations). No result values, no scheme comparison, no winner shown.

## Figure-number mapping / offset note
Supplementary JPG file names map DIRECTLY to paper figure numbers (verified by opening each):
  40104_2023_872_Fig1_HTML.jpg = Fig 1 ... Fig5_HTML.jpg = Fig 5. NO offset.
Fig. 2 shows realized numeric Gain/Inbreeding axes, so it is treated as a RESULT figure and kept
reviewer-only (only the workflow schematic Fig. 1 is placed in model_input).

## Resolution note
Figures were extracted from Europe PMC web-resolution JPGs (~780 px wide; multi-panel figures
taller). They are legible for review but are NOT 300-DPI print masters. The saved PNGs carry a
300-DPI tag after autocrop, but for publication-quality vector originals cite source/paper.pdf.
Figs 3-5 use color-coded lines to distinguish the 7 schemes (authors' original design; two
stacked panels A = genetic trend, B = pedigree inbreeding).

## value_status summary (candidate_results.csv)
All 56 rows REPORTED_EXACT (printed in Table 2 and Table 3 as mean +/- SD).
No DIGITIZED / DERIVED / NOT_AVAILABLE rows: every plotted trajectory (Figs 3-5) has its
summary dG/dF reported numerically in Table 2, so no graph-only digitization was required.
