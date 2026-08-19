# Result sources — where each answer lives in the paper

**Case:** MoBPS_Hassanpour2024_resource_allocation
**Paper:** Hassanpour et al. (2025) G3 15(2):jkae248. DOI 10.1093/g3journal/jkae248 (CC BY).
**PDF in this package:** `source/paper.pdf` (Europe PMC render, 14 pages). Page
numbers below are the printed journal page numbers; the PDF page index differs by
a small offset (the article body starts around PDF page 2). Figures are located by
caption text, which is unambiguous.

> Reviewer-only. Records the exact location and provenance of every result in
> `candidate_results.csv`, `reference_summary.md`, and `important_discussion.txt`.
> NOT part of the model_input package.

---

## 1. Figures (results) — location and content

| Figure | Printed page | What it shows | Archived render |
|--------|--------------|---------------|-----------------|
| Figure 4 | p.6 | Scenario-1 realized outcome over 100 replicates: (a) genetic gain (sigma_a), (b) average kinship/inbreeding (IBD). Red dashed = mean, blue = density. | `result_figures/figure_04_scenario1_outcome.png` |
| Figure 5 | p.6-7 | Suggested optima per iteration for x1 (a), x2 (b), x3 (c), and binary x4 (d); black horizontal line = reference optimum from >100,000 simulations (Hassanpour et al. 2023). | `result_figures/figure_05_optima_convergence.png` |
| Figure 6 | p.7 | Performance of suggested optima per iteration (kernel regression, Scenario 1); black line = reference optimum. | `result_figures/figure_06_performance_per_iter.png` |
| Figure 7 | p.7-8 | Suggested optima across iterations for Scenario 2 (x2 vs x3 pathway); black circle = reference optimum. | `result_figures/figure_07_scenario2_optima.png` |
| Figure 8 | p.8 | Scenario-2 optimum estimates across iterations (initial population + iterations 5-40); kernel-density regions. | `result_figures/figure_08_scenario2_estimates.png` |
| Figure 9 | p.9 | Share of the binary variable being active per iteration, Scenario 3a (a) and 3b (b). | `result_figures/figure_09_binary_variable_share.png` |

Method figures NOT included as results (they are the input/method diagrams):
Fig. 1 (EA procedure, p.3) and Fig. 2 (dairy scheme, p.3) are in
`model_input/` (image_02.png and image_01.png). Fig. 3 (Snakemake workflow, p.5)
is a workflow illustration, not a result.

---

## 2. Text-exact result numbers (REPORTED_EXACT) — quote + location

| Value | Verbatim quote | Location |
|-------|----------------|----------|
| Scenario 1 optimum x1=2,368, x2=175, x3=19 | "a final optimum of 2,368 test daughters and 175 test bulls, of which 19 test bulls are selected (x1 = 2,368, x2 = 175, x3 = 19)" | Results, p.6 |
| Scenario 1 objective m = **107.041** | "an expected outcome for the target function of 107.041" | Results, p.6 |
| Scenario 1 genetic gain g = **9.07** sigma_a | "a genetic gain of 9.07 genetic standard deviations (Fig. 4a)" | Results, p.6 |
| Scenario 1 inbreeding f = **0.0426** | "increase of the inbreeding level of 0.0426 (Fig. 4b)" | Results, p.6 |
| Objective **107.038** after **7 iterations** | "even after seven iterations a value of 107.038 for the target function based on kernel regression was obtained" | Results, p.6 |
| Reference optimum via **>100,000 simulations** | "the estimated optima through comprehensive exploration, achieved by conducting over 100,000 simulations utilizing kernel regression (Hassanpour et al. 2023)" | Fig. 5 caption / Results, p.6-7 |
| Scenario 2 optimum x1=2,374, x2=167, x3=19 (40 iters) | "we obtain an optimum very similar ... x1 = 2,374, x2 = 167, and x3 = 19 after 40 iterations" | Results, p.6-7 |
| Scenario 3a optimum x=(2,365,179,20,0), x4 inactive | "the binary variable not being active (x = (2,365, 179, 20, 0))" | Results |
| Scenario 3b optimum x=(2,361,175,20,1), objective **107.200** | "the binary is active in scenario 3b which allows for a higher overall value of the target function of 107.200 ... x = (2361, 175, 20, 1)" | Results |
| Scenario 3b significance **P < 0.00663** | "a statistically significant improvement based on a t-test (Student 1908) (P < 0.00663)" | Results |
| Binary share 18% / 25% (3a/3b) | "18%/25% of the parameter settings of the respective alternative binary setting (Fig. 9a and b)" | Results |

---

## 3. Method / setup parameters — location

| Item | Location |
|------|----------|
| Objective m = g - 50*f; 10 generations (5yr burn-in + 10yr) | Materials and methods, Scenario 1 (p.3) |
| Budget 10M EUR; housing 3,000 EUR/bull, 4,000 EUR/cow; budget constraint | Scenario 1 (p.3) |
| Decision variables x1/x2/x3 (Fig. 2) | Scenario 1 (p.3) |
| Trait milk yield, h2=0.30, pedigree BLUP, no genomic selection | Scenario 1 (p.3) |
| Seed bounds 100<=x2<=700, 3<=x3<=30 (initialization only) | Step 1 (p.3) |
| Budget scaling of x1/x2 to full budget | Step 1 (p.3) |
| MoBPS as simulator; scripts URL; 100 replicates per design | Step 2 (p.3) |
| Scenario 2 reduced search space (excludes 2,368/175/19; 300<=x2<=500, 15<=x3<=25) | Scenario 2 (p.3-4) |
| Scenario 3 binary x4 (h2 0.30->0.32), cost variants 3a/3b, new budget constraints | Scenario 3 (p.4) |
| Compute: ~15 min/sim, ~5 GB RAM, Snakemake v7.21.0, SLURM | Computer hardware (p.5) |

---

## 4. Author recommendation / conclusion — location

| Recommendation | Location |
|----------------|----------|
| Use the EA + kernel-regression + Snakemake framework; robust, far fewer simulations, handles class variables | Conclusion; Discussion (Evaluating performance) |
| Dairy optimum ~ 2,368 test daughters / 175 test bulls / 19 sires | Results, p.6 |
| Improved phenotyping (x4=1) only worthwhile when cheap (3b, not 3a) | Results (Scenario 3a/3b) |
| Prefer manual/visual human assessment of the optimum; consider multiple target functions | Discussion (Practical considerations; Termination criteria) |

---

## 5. Provenance / caveats

- All result numbers above are **text-exact (REPORTED_EXACT)** quotes; Figures 4-9
  visualize these (densities, convergence paths) but the reported optima and the
  objective/gain/inbreeding values are stated numerically in the Results text.
- The Scenario-1 optimum **exactly equals** the previous study's optimum; the
  authors note this exact match is "mostly ... a coincidence" because stochastic
  evaluation causes run-to-run deviation (see important_discussion.txt, block B).
- No SD/SE/CI are printed for the reported optima; `sd/se/ci_*` are left blank in
  `candidate_results.csv`. The distributions (Fig. 4) show spread but are not
  tabulated.
- The full base-population/simulation configuration is in the published scripts
  (github.com/AHassanpour88/Evolutionary_Snakemake) and the previous study
  (Hassanpour et al. 2023, doi:10.1093/g3journal/jkad217), not in this paper's text.
