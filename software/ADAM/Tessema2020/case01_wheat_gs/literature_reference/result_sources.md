# Result sources — ADAM_Tessema2020_wheat_gs (REVIEWER-ONLY)

Maps each headline result to its exact location in Tessema et al. 2020 (Front. Genet. 11:578123).
Page numbers refer to the article's printed page footer.

## Headline results -> location

| Result | Location |
|---|---|
| Annual genetic gain, PS 0.035-0.049 vs GS 0.183-0.186 (5 correlation levels) | **Table 1** (printed p7) |
| SD of genetic response, PS 0.310-0.378 vs GS 1.127-1.143 | **Table 1** (printed p7); also stated in Results text "Genetic Gain" |
| "GS ... has tripled genetic gain" / "3-fold" summary | Abstract (p1); Results "Genetic Gain" (p6-7); Discussion (p9, "was 3-fold") |
| GS advantage holds across all 5 correlation levels; AYT gain not significantly different among correlations | Results "Genetic Gain" (p6-7) |
| Correlation level affects PYT gain (higher corr -> higher PYT gain under GS) | Results "Genetic Gain" (p7) |
| Selection accuracy higher under GS than PS | Results "Prediction Accuracy" description + Discussion (p9) |
| Genetic variance rises F1->F5 then falls; GS loses variance faster; PS ~40% more variance at end (corr 0.9) | Results "Genetic Variance per Cycle" (p7-8) + Discussion (p9) |

## Table 1 column-order note (IMPORTANT for parsing)
The printed Table 1 header is `Scenario | Delta_G (PS) | Delta_G (GS) | SD (GS) | SD (PS)` — the two
Delta_G columns come first (PS then GS), followed by the two SD columns (GS then PS). This is
confirmed by the Results sentence: *"The SD of the individual estimates for AYT ranged 0.310-0.378
for PS whereas for GS the range is 1.127-1.143."* Do NOT misread the 1.127-1.143 values as a
gain ratio; they are the GS standard deviations.

## Figure inventory (source -> case file)

| Source figure | Content | Classification | Case file |
|---|---|---|---|
| Figure 1 (caption p3, image p2) | 25-yr overlapping-cycle program timeline | design schematic | model_input/input_images/figure_01_breeding_program_structure.png |
| Figure 2 (caption p5, image p4) | PS vs GS breeding scheme, F1->F8 stages | design schematic | model_input/input_images/figure_02_ps_vs_gs_breeding_scheme.png |
| Figure 3 (caption p6, image p5) | Genetic gain over time, PS vs GS, PYT & AYT | RESULT | literature_reference/result_figures/figure_03_genetic_gain_over_time.png |
| Figure 4 (caption p8, image p7) | Genetic variance within a single cycle (F1->F8) | RESULT | literature_reference/result_figures/figure_04_genetic_variance_per_cycle.png |
| Figure 5 (caption p9, image p8) | Change in genetic variance over 25 yr | RESULT | literature_reference/result_figures/figure_05_genetic_variance_over_25yr.png |

**Caption/image offset note:** in this Frontiers PDF the figure image is embedded on the page
BEFORE its caption page (image p2 / caption p3, etc.). Figures rendered at 300 DPI and autocropped
to the image bounding box.

## Resolution note
All five figures extracted at 300 DPI. Faithful-design characteristics accepted as-is (not
extraction defects): Fig 3 uses two similar reddish series; Figs 3-4 have dense direct F-stage
point labels in peak regions; Fig 5 has a title typo "varaince" and a legend only on the right
panel. None affect legibility or interpretation.

## Numeric-table completeness
The paper reports **only Table 1** for numeric results (annual genetic gain + SD, both strategies
x five correlations = the 20 REPORTED_EXACT values in candidate_results.csv). Selection-accuracy
values and per-cycle/over-time genetic-variance values are presented **only in figures/text**, so
they are recorded as NOT_AVAILABLE pointers in candidate_results.csv.
