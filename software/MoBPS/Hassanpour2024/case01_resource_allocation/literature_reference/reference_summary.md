# Literature reference summary

**Case:** MoBPS_Hassanpour2024_resource_allocation
**Paper:** Hassanpour A., Geibel J., Simianer H., Pook T. (2025). "Optimization of
breeding program design through stochastic simulation with evolutionary
algorithms." *G3 Genes|Genomes|Genetics* 15(2):jkae248.
DOI: 10.1093/g3journal/jkae248. Open access (CC BY). PMCID: PMC11708219.

> NOTE (reviewer-only): this file contains the answers and is NOT part of the
> model_input package.

## 1. Simulation purpose
Find the resource-allocation design of a traditional dairy-cattle breeding program
(numbers of test daughters x1, test bulls x2, selected sires x3) that maximizes an
objective function balancing genetic gain against inbreeding, subject to a fixed
annual budget. More broadly, the paper introduces an *optimization framework* — an
evolutionary algorithm (EA) with a kernel-regression core, wrapped in Snakemake —
that uses MoBPS stochastic simulations to solve such breeding-design problems with
far fewer simulations than a full grid/kernel-regression search.

## 2. Software and version
Simulator: **MoBPS** (Pook et al. 2020), R package. Optimizer: a custom
evolutionary algorithm (this paper) with kernel regression, orchestrated by
Snakemake v7.21.0 on a SLURM cluster. Scripts:
https://github.com/AHassanpour88/Evolutionary_Snakemake (scripts/).

## 3. Decision variables compared
- **Primary (continuous / large-discrete):** x1 = number of test daughters,
  x2 = number of test bulls, x3 = number of selected sires.
- **Optional class variable:** x4 in {0,1} = activate improved phenotyping
  (h2 0.30 -> 0.32) at extra cost per cow (Scenario 3a: 1,000 EUR; 3b: 10 EUR).
- The paper also compares the *optimizer's* behaviour across three scenarios
  (baseline; reduced search space; added class variable).

## 4. All candidate scenarios
This is a continuous optimization, not a fixed candidate list. Scenarios:
- **Scenario 1** — baseline dairy scheme; full search space.
- **Scenario 2** — same problem but the initial search space *excludes* the known
  optimum (300<=x2<=500, 15<=x3<=25) to test whether the EA can still find it.
- **Scenario 3a/3b** — add binary x4 (improved phenotyping) at two cost levels.

## 5. Simulation horizon / time range
10 generations = 5 years of burn-in + 10 years of future breeding, per design.

## 6. Replicate count
100 replicates per candidate design (used for mean and variance of the objective).

## 7. Seed information
Stochastic workflow; no single reported seed. Robustness shown via independent
runs converging to near-identical optima and 100 replicates per design.

## 8. Primary metric
Objective function m(x) = g(x) - 50 * f(x), where g = expected genetic gain
(in additive genetic SD, sigma_a) and f = expected inbreeding (IBD kinship) after
10 generations. Maximized.

## 9. Secondary metrics
Genetic gain g (sigma_a); inbreeding level f (IBD kinship); number of simulations
/ iterations required to reach a stable optimum (computational efficiency).

## 10. Per-candidate main results
(See candidate_results.csv. All values are REPORTED_EXACT text values.)
- **Scenario 1 optimum:** x1 = 2,368, x2 = 175, x3 = 19; objective m = **107.041**;
  genetic gain g = **9.07** sigma_a; inbreeding f = **0.0426** (means of 100 reps).
  This **exactly matches** the reference optimum from the previous kernel-regression
  study (Hassanpour et al. 2023), which required **>100,000 simulations**.
- **Efficiency:** the EA reached m = 107.038 after only **7 iterations** (vs
  >100,000 simulations for the reference grid).
- **Scenario 2 optimum** (known optimum excluded from initial search): x1 = 2,374,
  x2 = 167, x3 = 19 after 40 iterations — essentially the same optimum; objective
  on par with Scenario 1 after ~7 iterations.
- **Scenario 3a** (improved phenotyping costs 1,000 EUR/cow): optimum
  x = (2,365, 179, 20, **0**) — the binary is **not** activated (not worthwhile).
- **Scenario 3b** (improved phenotyping costs 10 EUR/cow): optimum
  x = (2,361, 175, 20, **1**) — the binary **is** activated, giving a higher
  objective m = **107.200**, a statistically significant improvement (t-test
  P < 0.00663).

## 11. Raw-numerical ranking
Not a ranking of discrete candidates but a located optimum. Across scenarios the
EA converges to essentially the same allocation (~2,360-2,375 test daughters,
~167-179 test bulls, ~19-20 selected sires), demonstrating robustness. For the
class variable, x4=1 beats x4=0 only when the extra phenotyping cost is low (3b),
not when it is high (3a).

## 12. Author's overall recommendation
- **Method recommendation:** use the EA + kernel-regression + Snakemake framework
  to optimize breeding-program designs; it robustly finds the (near-)optimal
  allocation with a **massively reduced number of simulations** and handles both
  continuous and class variables.
- **For the dairy case:** the optimal allocation is ~2,368 test daughters, ~175
  test bulls, and ~19 selected sires under the 10M EUR budget. Improved phenotyping
  is worth activating only if its extra cost is low (Scenario 3b), not if it is
  high (Scenario 3a).

## 13. Basis for the recommendation
The EA's iterative simulate-select-mutate loop, with kernel regression to smooth
stochastic noise, reaches the same optimum as an exhaustive >100,000-simulation
search in ~7 iterations, and recovers the optimum even when it is excluded from the
initial search space (Scenario 2). The class-variable decision (3a vs 3b) follows
directly from the cost/heritability trade-off in the objective.

## 14. Trade-offs discussed
- **Genetic gain vs inbreeding:** encoded directly in the objective (weight 50 on
  f). Different weightings would move the optimum; the authors suggest running the
  EA under several target functions and letting a breeder pick.
- **Solution quality vs computational cost:** the whole point — near-optimal
  designs at a fraction of the simulations; larger/complex problems may need bigger
  initial populations (a few thousand) and more iterations.
- **Objective-function stability vs individual-parameter variability:** the
  objective can be stable while individual x1/x2/x3 vary across iterations, giving
  breeders logistically flexible alternative allocations with similar performance.
- **Class-variable value vs cost:** improved phenotyping pays off only when cheap.

## 15. Important limitations
- The "optimum" is near-optimal, not provably exact; the exact match in Scenario 1
  is described by the authors as partly coincidental (stochastic evaluation causes
  run-to-run deviations).
- Results depend on the chosen objective function and its weighting (50), which is
  hard to specify perfectly for a real program; manual/visual human assessment of
  the suggested optimum is recommended.
- EA design choices (mutation rate, initial population size, termination) are
  problem-dependent and not auto-tuned; defaults are a baseline.
- The dairy scheme is deliberately simplified (single trait milk yield, h2=0.30,
  pedigree BLUP, no genomic selection); base-population/simulation details live in
  the scripts, not the paper text.
