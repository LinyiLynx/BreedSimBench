# Case Overview — MoBPS_Hassanpour2023_kernel_opt

**Case name:** Kernel-regression optimization of a budget-constrained dairy-cattle genomic breeding
program (test daughters × test bulls × selected sires).

**Simulation software:** MoBPS (Modular Breeding Program Simulator; Pook et al. 2020, 2022), R
package for stochastic simulation of animal/plant breeding programs. Optimization layer:
Nadaraya–Watson kernel regression over sampled parametrizations + iterative grid refinement
(brute-force on the smoothed surface; GA/DEoptim/GenSA/optimr tested as scalable alternatives).

**Species:** Dairy cattle (*Bos taurus*) — a deliberately simplified single-cohort "toy" example.

**Breeding program type:** Single-cohort dairy genomic-selection scheme. Test bulls are
genomically/progeny-tested via phenotypes recorded on their test daughters; a subset of tested
bulls is selected as sires of the next generation. Evaluated over a 15-year horizon.

**Decision variable:** The interdependent integer triple **x = (x1, x2, x3)** —
x1 = number of test daughters per test bull (drives genomic-prediction accuracy),
x2 = number of test bulls (candidate sire pool),
x3 = number of selected sires (controls selection intensity vs kinship).
Coupled by a fixed annual budget: `4,000·x1 + 3,000·x2 ≤ 10,000,000 €`; x2 and x3 chosen within
bounds, x1 derived from the remaining budget.

**Candidate levels:** Continuous/integer search over the feasible region — bounds `100 ≤ x2 ≤ 700`
and `3 ≤ x3 ≤ 30`; 60,000 parametrizations sampled; coarse 27×600 grid over (x3,x2) progressively
refined to 9×130 then 6×80. (Not a small fixed menu — this is a multi-parameter numerical
optimization.)

**Primary metric:** Composite target function **m(x) = g(x) − 50·f(x)** (to maximize), where
g = realized genetic gain after 15 years (true genomic values, `get.bv()`) and f = inbreeding of
newly born animals after 15 years (empirical kinship, `kinship.emp.fast()`). Weight 50 fixes the
gain-vs-diversity trade-off.

**Secondary metrics:** Individual components g (genetic gain, to maximize) and f
(inbreeding/kinship, to limit); stability/variance of the estimated optimum as a function of the
number of simulations.

**Input images:** 1 image in the model_input package — `image_01.png` = Figure 1, the
procedure/workflow diagram (Steps 1–4 + Repeat loop; variables x1/x2/x3). Method-only, media-checked
leak-free.

**Input completeness:** High. The model_input package fully specifies the simulator (MoBPS), the
program structure, the three budget-coupled decision variables and their bounds, the exact budget and
cost figures, the composite target function with its weight, the 15-year horizon, and the
recommended optimization approach (sample → simulate → kernel-smooth → iterate). Nothing needed to
attempt the task is withheld.

**Literature result completeness:** High. The paper reports the composite optimum at each of three
refinement iterations (final stabilized ≈ (2368, 175, 19), m = 107.1399), both single-objective
corner optima with their realized gain (g = 12.2) and inbreeding (f = 0.022), the number-of-
simulations robustness percentages (Fig 4), and an algorithm-vs-brute-force comparison (Suppl.
Table S2). All captured in `literature_reference/` (candidate_results.csv + reference_summary.md +
result figures).

**Code availability:** No public repository released for this paper (automated fetch: "no repo url
provided"). Reproducible in principle from MoBPS (Pook et al. 2020, 2022) + standard R optimization
packages (GA, DEoptim, GenSA, optimr) + `interp` for linear interpolation. Supplementary Tables
S1–S2 accompany the article.

**Closest current AI4B template:** Resource-allocation / program-design optimization under a budget
— closely related to the evolutionary-algorithm case AlphaSimR-MoBPS_Hassanpour2025_ea_wheat (same
group; this is the kernel-regression predecessor) and to MoBPS_Hassanpour2024_resource_allocation.
Shares the "maximize a composite gain-vs-diversity objective under a cost constraint" structure with
the AlphaSimR economic-optimization cases.

**AI4B category:** **B** — a single, well-posed optimization with a clear composite objective, but a
continuous multi-parameter search coupled by a budget and evaluated by a stochastic simulator (richer
than choosing among a fixed set of scenarios).

**Difficulty:** **Complex** — three budget-coupled integer parameters; a two-term trade-off objective
with an explicit diversity weight; a noisy, expensive simulator that must be smoothed before
optimizing; and iterative grid refinement. Tests whether the agent recovers the *interior*
gain-vs-diversity compromise (x3 ≈ 19) rather than collapsing to a corner, and whether it reasons
about the effect of the diversity weight and the budget.

**Main value for AI4B:** A clean, well-documented test of budget-constrained breeding-program
*design optimization* with a transparent composite objective and known corner solutions. Because the
gain-only and kinship-only corners are both reported, a reviewer can check not only whether the agent
finds a good composite design but whether it correctly locates that design *between* the two
single-objective extremes and explains the trade-off (accuracy from test daughters; selection
intensity vs kinship from selected sires). It also probes reasoning about simulation-count
reliability and about how the recommendation shifts with the diversity weight and budget.

## AI4B-V3 capability realization

The AlphaSimPy realization uses these generic, qualified packages:

- `capability.mon.genetic_gain.mean_true_value_monitoring.v1`
- `capability.mon.diversity_inbreeding.genomic_inbreeding.v1`
- `capability.mon.objective_aggregation.weighted_sum.v1`

The weighted objective preserves the paper's declared `gain - 50 × inbreeding`
direction and weight. AlphaSimPy reports marker-heterozygosity-deficit inbreeding on
the non-QTL panel with a current-population allele-frequency base; this is fidelity B
and is explicitly not claimed to be MoBPS's pedigree/IBD estimator. Monitoring outputs
are read-only and cannot feed selection.

The genomic-selection data path is leakage-closed: a cycle-0 founder cohort bootstraps
training, each completed cohort is appended to cumulative history, and prediction reads
only the previous completed-cycle training resource with a one-cycle lag. Current
candidate phenotypes, holdouts, and future records are excluded from their own GEBV fit.

The executable wave is deliberately a finite, source-derived selection-intensity slice:
it fixes `x1 = 2425` and `x2 = 100` from the declared budget equation and compares
`x3 = 3, 16, 30` through the generic `selection_fraction` decision variable. This
executes the new gain/diversity/objective capabilities and preserves candidate fairness,
but it does **not** claim to reproduce the paper's continuous three-dimensional
Nadaraya–Watson search. Supporting that outer-loop surrogate optimization remains a
separate capability expansion rather than an unreported approximation.

The runtime keeps sire and dam roles separate, as required by the public Supplementary
File S3 simulation script. Its 200-animal computational cohort contains 100 sire
candidates and a 100-animal scaled dam pool; the candidate selects 3, 16, or 30 sires,
while one-third of dams are retained invariantly. This preserves the source mechanism
(selected sires mate a much broader, independently selected cow pool) and avoids the
scientifically incorrect bottleneck produced by treating selected sires as both parents.
The dam census is fidelity B: the source uses 3000 selected cows from three 3000-cow
cohorts, whereas this executable slice preserves the ratio and role at smaller scale.

Wave LOC delta (case documentation, generated registries, and qualification evidence excluded):

| Scientific capability, contracts, and tests | Orchestration / authority machinery |
|---:|---:|
| +494 | +5 |

---

## Missing information
- **Exact composite optimum as a single "official" answer:** the paper reports the optimum at three
  successive iterations ((2377,163,18) → (2364,181,19) → (2368,175,19)); the third is described as
  stabilized. There is no single canonical tuple beyond "≈ (2368,175,19), m = 107.1399". Reviewers
  should accept any design in that neighbourhood.
- **Per-design realized g and f for the composite optimum** are not tabulated individually (only the
  composite m is given for the optimum; g and f are reported only for the two corner solutions).
- **No public code repository**, but the authors publish the exact MoBPS simulation script as
  Supplementary File S3 in the official Figshare record. Random seeds are sampled per run, so
  executions still cannot be reproduced bit-for-bit without the realized seed data.
- **Diversity-weight sensitivity is discussed qualitatively**, not quantified: the paper does not
  provide a table of optima at alternative weights (only the arbitrary weight 50 is solved).
