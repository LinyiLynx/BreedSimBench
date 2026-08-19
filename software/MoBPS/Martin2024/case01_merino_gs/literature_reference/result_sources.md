# Result sources — MoBPS_Martin2024_merino_gs

Reviewer-only (Part B). Maps every headline result reported in the case back to
its exact location in the source article, so a reviewer can confirm each value.

**Source article**
Martin R., Pook T., Bennewitz J., Schmid M., et al. (2025). "Genomic selection
strategies for the German Merino sheep breeding programme – A simulation study."
*Journal of Animal Breeding and Genetics* 142:251–262. DOI: 10.1111/jbg.12897.
Open Access (CC BY). Received 29 Feb 2024, accepted 20 Aug 2024.
Page numbers below are the printed journal page numbers (251–262).

---

## 1. Where each headline result lives

| # | Result (headline) | Value(s) | Location in article |
|---|---|---|---|
| 1 | Genetic gain increases with more genotypes; **marginal** gain decreases | qualitative + all scenario means | Abstract (p. 251); Results §3.1 (p. 6, Table 2); Discussion (p. 8) |
| 2 | Ram population — relative genetic-gain increase vs Ped, health (production) | GSTop25 **+13% (+13%)**; GSTop50 **+18% (+17%)**; GS100 **+26% (+21%)** | Abstract (p. 251); Results §3.1 text (p. 6) referencing Table 2 |
| 3 | Ram population — adding female genotyping (GS100+Top25/+Top50/+100) | ~**+33–34% (+30–31%)**; the three not significantly different on the ram side | Results §3.1 (p. 6); Discussion (p. 8) |
| 4 | Ewe population — relative genetic-gain increase vs Ped | male-only **+5% (+4%) → +13% (+9%)**; +female **+20/22/23% (+17/20/20%)** | Results §3.1 (p. 6), Table 2 |
| 5 | Mean genetic gain (genetic-SD units) per scenario/cohort/trait | e.g. ram health: Ped **1.380**, GSTop25 **1.554**, GSTop50 **1.632**, GS100 **1.734**, GS100+Top25 **1.832**, GS100+Top50 **1.839**, GS100+100 **1.852** | **Table 2, p. 6** (full matrix of means ± SD) |
| 6 | Greatest **marginal** genetic gain = first step (Ped → GSTop25) | qualitative | Discussion §4.1 (p. 8): "the greatest marginal genetic gain was achieved when the top 25% of male lambs were genotyped" |
| 7 | Absolute gain larger for production trait; relative GS benefit larger for low-h² health trait | qualitative | Discussion (p. 9): "the relative increase in genetic gain was greater for the health trait with a lower heritability (0.1) [...]" |
| 8 | Mean EBV accuracy per scenario/cohort/trait | e.g. male-lamb health accuracies span ~**0.713 → 0.724** across scenarios; full matrix | **Table 3, p. 7** (means ± SD) |
| 9 | Accuracy — greatest marginal increase, male side = Ped → GSTop25; female side = GS100 → GS100+Top25 | qualitative + Table 3 values | Results §3.2 (p. 6–7); Table 3 (p. 7) |
| 10 | GS more beneficial on the **male** side (higher selection intensity / more offspring per ram) | qualitative | Results (p. 7): "Genomic selection was more beneficial on the male side because of the higher replacement rate (20% in females [...])"; Discussion (p. 8, cf. Granleese et al. 2019) |
| 11 | Inbreeding lower for all GS scenarios than for Ped | graph-only trend (≈0.015 → 0.031–0.036 over 10 cycles) | **Figure 3, p. 8** (inbreeding level vs breeding cycle) |
| 12 | Average heterozygosity higher for GS than for Ped | graph-only trend (≈0.360–0.380) | **Figure 4, p. 8** (heterozygosity vs breeding cycle) |
| 13 | Preselecting lambs to genotype (on EBV) beats random selection of the same number | qualitative | Discussion §4.1 (p. 8) |
| 14 | RECOMMENDATION: genotyping ALL animals maximizes gain + accuracy; top-25% male preselection has the **greatest relative benefit** (most cost-favourable) | qualitative | Discussion §4.3 (p. 10) + Conclusion (p. 10–11) |
| 15 | CAVEAT: detailed economic evaluation required before implementation (economics not modelled here) | qualitative | Discussion §4.3 (p. 10) |
| 16 | LIMITATION: number of simulated breeding cycles too small to detect pronounced inbreeding-rate differences between scenarios | qualitative | Discussion §4.2 (p. 9) |

All numeric values above are captured row-by-row in `candidate_results.csv`
(99 rows). Graph-only trends (rows 11–12) are stored there with
`value_status = NOT_AVAILABLE` and the trend described in the `notes` field,
citing Figures 3 and 4 respectively.

---

## 2. Figure inventory (this case)

| File | Paper figure | Content | Package |
|---|---|---|---|
| `model_input/image_01_simulation_timeline.png` | **Figure 1** (p. 3) | Simulation timeline schematic (burn-in → cycle 0 → 10 evaluated cycles). Contains only structural cycle counts (5 / 10 / 0 / 10) — leak-free. | model input (Part A) |
| `model_input/image_02_breeding_scheme_cohorts.png` | **Figure 2** (p. 4) | Breeding scheme with cohort structure and cohort sizes (male/female lambs, new/old/active rams and ewes). Structural counts only — leak-free. | model input (Part A) |
| `literature_reference/result_figures/figure_03_inbreeding.png` | **Figure 3** (p. 8) | Inbreeding level vs breeding cycle, all 7 scenarios (RESULT). | reviewer (Part B) |
| `literature_reference/result_figures/figure_04_heterozygosity.png` | **Figure 4** (p. 8) | Average heterozygosity vs breeding cycle, all 7 scenarios (RESULT). | reviewer (Part B) |

**Supplementary figure-number offset (IMPORTANT for anyone re-extracting):**
The publisher supplementary raster files are NOT numbered in paper-figure order.
Verified mapping (by visual content inspection, not filename):

| Supplementary file | = Paper figure |
|---|---|
| `JBG-142-251-g003.jpg` | Figure 1 (timeline schematic) |
| `JBG-142-251-g001.jpg` | Figure 2 (breeding scheme + cohorts) |
| `JBG-142-251-g004.jpg` | Figure 3 (inbreeding) |
| `JBG-142-251-g002.jpg` | Figure 4 (heterozygosity) |

**Resolution note:** All four figure PNGs were extracted from the embedded
supplementary raster JPGs (~709 px wide, web resolution). They are autocropped
(threshold 248, pad 16) and tagged 300 DPI, and are fully legible for review,
but they are NOT true 300-DPI print masters. For vector-quality originals, cite
`source/paper.pdf` (Figures 1–4 on pp. 3, 4, 8, 8).

**Figure 4 media-QC note:** The automated media check flagged Figure 4 for
overlapping curves / non-colourblind palette. This reflects the *original
authors'* figure design (seven closely-spaced heterozygosity trajectories), not
an extraction defect. All seven scenarios and the legend are present and
legible. The published figure has not been altered.

---

## 3. Notes on withheld content

The full quantitative answer set (Tables 2 and 3 matrices, all relative-gain and
accuracy percentages, the recommendation, and the inbreeding/heterozygosity
trends) is RESULT / CONCLUSION content. It is confined to this reviewer package
(`candidate_results.csv`, `reference_summary.md`, `important_discussion.txt`,
`result_figures/`) and does NOT appear anywhere in `model_input/`.
