# Reference Summary — MoBPS_Hassanpour2023_kernel_opt (REVIEWER-ONLY, Part B)

**Source:** Hassanpour A., Geibel J., Simianer H., Pook T. (2023). *Optimization of breeding
program design through stochastic simulation with kernel regression.* G3 Genes|Genomes|Genetics
13(12):jkad217. DOI 10.1093/g3journal/jkad217. PMC10700053. Open access, CC BY.

> This file contains the published ANSWERS (optimal parametrization, corner solutions, realized
> gain/inbreeding, figures with values). It is for reviewers only and must NOT be copied into the
> `model_input/` package.

## 1. What the paper does
Introduces a general framework for the **numerical optimization of a breeding-program design** that
goes beyond simple scenario comparison. Instead of comparing a handful of hand-picked designs, it
treats program design as a continuous optimization problem: sample many parametrizations, evaluate
each by stochastic simulation, smooth the noisy simulation output with **kernel regression**
(Nadaraya–Watson), and iteratively refine the search grid toward the optimum. The engine is
**MoBPS** (Modular Breeding Program Simulator; Pook et al. 2020, 2022).

## 2. The decision problem (toy dairy-cattle example)
- Decision variable is the triple **x = (x1, x2, x3)** = (number of test daughters, number of test
  bulls, number of selected sires), all non-negative integers.
- **Budget coupling:** fixed annual budget 10,000,000 €; cost 3,000 €/bull, 4,000 €/cow. Formally
  `4,000·x1 + 3,000·x2 − 10,000,000 ≤ 0`. In sampling, x2 and x3 are drawn uniformly within bounds
  and x1 is set to the largest affordable value.
- **Explicit bounds used:** `100 ≤ x2 ≤ 700`, `3 ≤ x3 ≤ 30` (chosen to exclude designs expected to
  be inefficient; the authors note these may need loosening if the optimum lands on a corner).
- **Target function (to maximize):** `m(x) = g(x) − 50·f(x)`, where g = realized genetic gain after
  15 years (true genomic values, `get.bv()`), f = inbreeding of newly born animals after 15 years
  (empirical kinship, `kinship.emp.fast()`). Weight 50 chosen so the two goals carry roughly equal
  importance given the observed ranges of g and f (authors note the weight is arbitrary/program-
  specific and defines the trade-off).

## 3. Optimization method
- Sample **60,000** candidate parametrizations for broad coverage of the feasible region.
- Simulate each design in MoBPS, record realized g and f.
- Smooth the noisy g, f (and hence m) surfaces with a **Nadaraya–Watson kernel estimator**; linear
  interpolation was also tried but did not produce a smooth-enough surface for optimization.
- **Iterative grid refinement:** start on a coarse 27×600 grid over (x3, x2), narrow to the
  promising window, add simulations, shrink bandwidth, repeat.

## 4. RESULT — composite optimum (the recommendation)
The optimum was tracked across three refinement iterations (values are the answers):

| Iteration | Extra sims | Grid | Optimum (x1, x2, x3) | m = g − 50·f | Figure |
|---|---|---|---|---|---|
| Initial full space | 60,000 | 27×600 | **(2377, 163, 18)** | 107.1139 | Fig 2d |
| Second | +50,000 | 9×130 | **(2364, 181, 19)** | 107.1205 | Fig 3b |
| **Third (final)** | +12,000 | 6×80 | **(2368, 175, 19)** | **107.1399** | Fig 3c |

- First iteration also surfaced **three local optima**: (2377,163,18)→107.1139, (2375,166,15)→107.1073,
  (2362,184,20)→107.0834; all three fell inside 120≤x2≤250, 13≤x3≤22, which defined the second-iteration
  window.
- **Headline recommendation:** the optimum stabilizes at roughly **~2370 test daughters, ~175 test
  bulls, ~19 selected sires** — i.e. spend the budget on high per-bull phenotyping accuracy (many
  test daughters) while keeping a moderate sire pool and moderate selection intensity (19 of the
  tested bulls used as sires) to balance gain against kinship.

## 5. RESULT — corner solutions (single-objective extremes)
- **Gain-only** (if g were the sole objective, Fig 2a): optimum **(2425, 100, 3)** with realized
  **genetic gain g = 12.2**. Interpretation: maximize test daughters (accuracy) and minimize
  selected sires (x3 = 3, the lower bound → maximum selection intensity), pushing gain up but
  accelerating inbreeding.
- **Kinship-only** (if limiting inbreeding were the sole objective, Fig 2b): optimum
  **(2425, 100, 30)** with realized **inbreeding coefficient f = 0.022**. Interpretation: use as many
  selected sires as possible (x3 = 30, the upper bound → lowest selection intensity) from a small
  test-bull pool to minimize kinship, at the cost of gain.
- The composite optimum sits **between** these corners: x3 ≈ 19 (not 3, not 30), trading a little
  gain for materially lower inbreeding.

## 6. RESULT — sensitivity to number of simulations (Fig 4)
Reliability of the estimated optimum rises sharply with simulation count. Share of runs whose
estimated global maximum falls in the final chosen window (130≤x2≤210, 15≤x3≤21):

| Simulations | Share in final window |
|---|---|
| 1,000 | 18% (and 21% land in a corner solution, 100≤x2≤150) |
| 10,000 | 33% |
| 20,000 | 41% |
| 60,000 | 56% |

At low simulation counts the estimate is dominated by stochastic noise (often mislocating the
optimum to a corner); large counts concentrate the estimate near the true optimum.

## 7. RESULT — optimization algorithms vs brute force
All reported optima were obtained by **brute-force** evaluation of the smoothed target surface. As a
scalability check, standard optimizers (GA, DEoptim, GenSA, optimr) were run on both the linear-
interpolation and kernel-regression surfaces (Supplementary Table S2). On the kernel-regression
surface all algorithms converged to solutions only marginally worse than brute force; GA and DEoptim
gave the smallest average distance to the first-iteration optimum (2377,163,18). `optimr` was
sensitive to the starting point (good guess x2=200, x3=20 converged well; a worse guess did not).

## 8. How the recommendation shifts (author discussion)
- **Diversity weight:** the weight 50 was chosen arbitrarily to keep the optimum inside the search
  space. A company prioritizing production would use a **smaller** weight on f (optimum moves toward
  the gain corner: fewer selected sires, higher intensity). A conservation program would use a
  **larger** weight on f (optimum moves toward the kinship corner: more selected sires).
- **Budget:** larger/smaller budget rescales how many test daughters/bulls are affordable and hence
  moves the feasible frontier and the optimum.

## 9. Figures in this package (reviewer-only)
- `figure_02_nadaraya_watson_surfaces.png` — Fig 2: (a) ĝ genetic-gain surface, (b) f̂ inbreeding
  surface, (c) composite m̂ via linear interpolation (grainy — motivates kernel regression),
  (d) composite m̂ via kernel regression (smooth). Axes: x = test bulls (100–700), y = selected
  sires (~1–30).
- `figure_03_composite_contour_iterations.png` — Fig 3: smoothed composite contour over the three
  refinement iterations (a/b/c), with optimum dots (~180, 19) and shrinking search rectangles.
- `figure_04_optimum_estimates_by_simcount.png` — Fig 4: density of estimated optima at 1,000 /
  10,000 / 20,000 / 60,000 simulations, showing convergence toward ~150–200 test bulls, ~15–17 sires.
- (Fig 1, the procedure/workflow diagram, is method-only and lives in `model_input/image_01.png`.)

---

**Category / difficulty (reviewer note).** AI4B category **B** (single well-posed optimization with a
clear composite objective, but a continuous multi-parameter search coupled by a budget and evaluated
by stochastic simulation — richer than a fixed menu of scenarios). Difficulty **Complex**: three
budget-coupled integer parameters, a two-term trade-off objective with an explicit weight, a noisy
simulator requiring smoothing, and iterative grid refinement. This is the kernel-regression
predecessor (same group) to the evolutionary-algorithm paper Hassanpour2025; useful for testing
whether AI4B can (i) recover the interior gain-vs-diversity compromise rather than a corner, and
(ii) reason about the effect of the diversity weight and budget. **Code:** no public repository was
released for this paper (methods rely on MoBPS + standard R optimization packages).
