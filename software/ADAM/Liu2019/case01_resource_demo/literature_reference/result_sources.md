# Result sources (reviewer-only) — ADAM_Liu2019_resource_demo

Maps every headline result used in this case to its exact location in the source.

> Liu H, Tessema BB, Jensen J, Cericola F, Andersen JR, Sørensen AC. *ADAM-Plant …* Front. Plant
> Sci. 2019;9:1926. doi:10.3389/fpls.2018.01926. PMC6333911. (CC BY 4.0.)

## Headline results → source location

| Result | Source location |
|---|---|
| Rate of genetic gain for YA (gen 11–25): PS 0.08–0.15, GS 0.26–0.38, SPB 0.28–0.46 | **Table 1** (p13), columns "1G" (rate of genetic gain) for PS/GS/SPB |
| Genetic variance for YA at gen 25: PS ≈1.45–1.48, GS ≈0.53–0.55, SPB ≈0.57–0.65 | **Table 1** (p13), columns "Variance" for PS/GS/SPB |
| Ranking of rate of genetic gain: **SPB > GS > PS** | Results text (p10): SPB "highest … 2–2.5 times higher than … PS … 7–20% higher than … GS"; Table 1 |
| GS ~doubles genetic gain vs PS | Abstract; Discussion (p12): "adding 2000 genotypes per breeding cycle could result in 2 times higher genetic gain" |
| SPB further increases gain beyond GS | Abstract ("further increased considerably by speed breeding"); Results (p10) |
| Total genetic variance highest with PS, lowest with GS; not influenced by correlation | Results text (p10) |
| PS retains more variance (less allele fixation, less accurate selection) | Discussion (p12) |
| SPB maintains more variance than GS AND higher gain (parents updated faster) | Discussion (p12) |
| YP–YA correlation raises gain for all plans but does not change ranking or affect variance | Table 1 (trend across rows) + Results text ("variance was not influenced by the genetic correlation") |
| Resource/time cost: PS & GS ≈2 h 15–2 h 30 / replicate; SPB ≈6 h 40 / replicate (60 reps each) | Results text (p10, end of "An Example …" section) |

## Figure inventory (source → disposition)

| Source figure | Content | Disposition |
|---|---|---|
| Figure 1 | ADAM-Plant software architecture / data-flow (UML-style) | **Excluded from case** — generic engine documentation, not this program's design |
| Figure 2 | Program structure with parallel/overlapping annual cycles (25-yr horizon) | **model_input** `input_images/figure_01_program_structure_parallel_cycles.png` (design only) |
| Figure 3 | Speed-breeding program structure (F1–F4 compressed into 1 year) | **model_input** `input_images/figure_02_speedbreeding_structure.png` (design only) |
| Figure 4 | One cycle under phenotypic selection (per-stage line numbers, trials) | **model_input** `input_images/figure_03_cycle_phenotypic_selection.png` (design only; per-stage counts = selection intensities) |
| Figure 5 | Average YA breeding value over time — **PS only (RESULT)** | **reviewer-only** `result_figures/figure_05_YA_breeding_value_PS.png` |
| Figure 6 | One cycle under genomic selection (difference vs PS cycle) | **model_input** `input_images/figure_04_cycle_genomic_selection.png` (design only) |
| Figure 7 | Average YA breeding value over time — **PS vs GS (RESULT)** | **reviewer-only** `result_figures/figure_06_YA_breeding_value_PS_vs_GS.png` |
| Figure 8 | Average YA breeding value over time — **PS vs GS vs SPB (RESULT)** | **reviewer-only** `result_figures/figure_07_YA_breeding_value_PS_GS_speedbreeding.png` |

## Notes on resolution / extraction
- Figures rendered from the open-access PDF at 300 DPI and autocropped to the figure bounding box.
- The result figures (5, 7, 8) plot the *average YA breeding value against generation/time*; they
  visually show the same ranking as Table 1 (SPB ≥ GS > PS after the burn-in) and are retained only
  in the reviewer package.
- Table 1 reports point values only (no per-cell SE/SD); all Table-1-derived rows in
  `candidate_results.csv` are therefore `REPORTED_EXACT` with empty `sd`/`se`.
- Source page offset: the PDF's printed page numbers (1–15) match the "PAGE n" markers used above
  (Table 1 and the results/discussion text are on printed pages 10–13).
- Minor source typo preserved in the verbatim excerpt: "Brreding plan B" (for "Breeding plan B").
