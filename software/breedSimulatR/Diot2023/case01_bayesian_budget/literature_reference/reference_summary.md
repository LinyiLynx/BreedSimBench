# Literature Reference Summary — Diot & Iwata (2023)

**REVIEWER-ONLY. Contains the answers, results, and author conclusions. Do NOT expose to the model-input side.**

Paper: Diot J, Iwata H (2023). "Bayesian optimisation for breeding schemes." *Frontiers in Plant Science*
13:1050198. DOI 10.3389/fpls.2022.1050198. Open Access, CC BY. Simulation engine: **breedSimulatR**
(Diot & Iwata 2020); optimisation via **mlrMBO** (Bischl et al. 2017).

1. **Decision studied.** Two layers. (Primary) Does model-based **Bayesian optimisation (BO)** choose the
   free parameters of a genomic-selection breeding scheme better than a naive **random optimisation** baseline,
   under fixed breeder constraints? (Secondary) How do the optimal free parameters (iinit, i, Brep, phenop) depend
   on the constraints (heritability H2, number of cycles Ngen, budget B)?

2. **Design.** 4 free parameters (iinit = initial-generation selection intensity; i = later-generation selection
   intensity; Brep = share of budget to phenotyping; phenop = phenotyping period) optimised under 5 fixed
   constraints (B, Cp, Cn, Ngen, Popinit). 8 constraint scenarios (a-h) = H2 {0.3,0.7} x Ngen {5,10} x
   B {200xNgen, 600xNgen}, Cp=1, Cn=2. Objective = mean genotypic value of the FINAL population (stochastic).
   Two evaluation batches: batch 1 = 16 runs x (niter 50, q 8), n_eval 32; batch 2 = ~1024 runs x (niter 15, q 2),
   n_eval 1. Initial population: soybean mini-core, 3000 SNP / 1000 QTN, 20 chromosomes @ 1 Morgan. rrBLUP ridge
   prediction; TSP-ordered mating.

3. **Primary metric.** Objective-function value = mean genotypic value of the final population after Ngen cycles
   (maximise). Methods compared by (i) distribution of this value over independent re-evaluations of each method's
   returned setting, and (ii) proportion of pairwise (setting-vs-setting) comparisons won by BO.

4. **WINNER (primary comparison).** **Bayesian optimisation outperformed random optimisation in ALL eight
   scenarios**, on both the batch-1 (niter 50, q 8) and batch-2 (niter 15, q 2) comparisons. BO "finds breeding
   scheme parametrisations that provide good breeding improvement with regard to the entire parameter space and
   outperforms random optimisation." No scenario reversed this ranking.

5. **Magnitude — batch 1 (Table 1: % of the 32x32 = 1024 paired comparisons in which a representative BO scheme
   beat a representative random scheme).**
   - a (H2=0.3, Ngen=5,  B=5x200):  **83.11%**
   - b (H2=0.3, Ngen=5,  B=5x600):  **57.32%**
   - c (H2=0.3, Ngen=10, B=10x200): **56.35%**
   - d (H2=0.3, Ngen=10, B=10x600): **75.20%**
   - e (H2=0.7, Ngen=5,  B=5x200):  **52.25%**  (BO's WEAKEST scenario)
   - f (H2=0.7, Ngen=5,  B=5x600):  **86.43%**  (BO's STRONGEST scenario)
   - g (H2=0.7, Ngen=10, B=10x200): **73.93%**
   - h (H2=0.7, Ngen=10, B=10x600): **61.33%**
   "For half of the scenarios, Bayesian optimisation was better more than 67% of the time."

6. **Magnitude — batch 2 (Table 2: % of the ~1024x1024 paired comparisons; resource-limited setting niter 15,
   q 2, n_eval 1; number of optimisations 1017-1024 per cell after ~0.2% dropped for a library error).**
   - a: **56.99%** (1023 opt)   b: **66.24%** (1024)   c: **58.33%** (1020)   d: **65.23%** (1024)
   - e: **62.63%** (1020)        f: **74.90%** (1024, BEST)   g: **65.88%** (1017)   h: **73.24%** (1024)
   Lowest = scenario a (57%); highest = scenario f (75%). "For half of the scenarios, the Bayesian optimisation
   results were better in more than 65.6% of the cases." Overall: "the Bayesian optimisation method performed
   better than random optimisation for all scenarios."

7. **Optimisation behaviour (Fig 2).** BO matched random search on the first iteration but then quickly moved to
   higher-value regions and kept exploring high-value points; random search's evaluations stayed evenly spread
   across all iterations. BO's advantage is faster convergence to good regions under a limited evaluation budget.

8. **Explored region (Figs 3-4, PCA of the 4-D sample points).** BO initially explored the whole space, then
   concentrated on a specific high-value sub-region; the objective tended to be high there. That sub-region was
   NOT extensively visited by random optimisation — i.e. BO located a promising region random search largely
   missed.

9. **Optimal-parameter distributions differ by constraint (Figs 7-8, the key secondary finding).** The marginal
   distributions of the optimised parameters (iinit, i, Brep, phenop) from the ~1024 BO runs are NOT simple and
   DIFFER from scenario to scenario. Examples: iinit distributions are bimodal and relatively flat for some
   scenarios; i has different expected values across scenarios; for the small/large-budget short scenarios (b, f;
   Ngen=5, B=600xNgen) some parameter densities pile up at the boundary and spike very high. A PCA of the
   optimised parameters (Fig 8) shows the joint distributions for scenarios a and h have different, complex shapes
   with distinct centres of gravity.

10. **Mechanistic reading.** The differing optimal-parameter distributions imply (i) the four scheme parameters
    have constraint-dependent importance, and (ii) the objective surface likely has several local optima, which is
    what makes the problem hard and rewards a model-based search. This supports Henryon et al. (2014): the
    components of a scheme should be optimised jointly, and under the specific constraints.

11. **Author conclusion / recommendation.** Bayesian optimisation is a viable, flexible tool for tuning breeding
    schemes: it "can rapidly find breeding scheme parameters that yield good results regarding the entire parameter
    space" and beat naive search. Because the optimal parameters change with constraints, a **single general "rule
    of thumb" is NOT advisable — a "case by case" optimisation** matched to each breeder's resources is recommended.
    The method is engine-agnostic: any simulator that returns an objective (they name AlphaSimR,
    BreedingSchemeLanguage, breedSimulatR) can be wrapped by the same BO loop.

12. **Author caveats / limitations.** This is an explicit "first proof of concept": (i) only four numeric scheme
    parameters and simple constraints are optimised; (ii) BO by design cannot guarantee the global optimum; (iii)
    the objective is noisy (single-simulation returns in batch 2); (iv) a small fraction (~0.2%) of BO runs hit a
    library error and were dropped; (v) no G x E or year/location effects; (vi) constant, arbitrary chromosome
    length (1 Morgan) and a reduced 3000-SNP soybean subset; (vii) the fixed-iteration stopping criterion is a
    modelling choice (time- or target-based stopping is also possible).

13. **Conditional structure worth noting.** BO's margin over random search was smallest in scenario e
    (H2=0.7, Ngen=5, small budget: 52.25% batch 1) and largest in scenario f (H2=0.7, Ngen=5, large budget:
    86.43% batch 1). High heritability with a short horizon and a tight budget (e) is where random search comes
    closest to BO; a larger budget at the same H2/horizon (f) is where BO helps most. There is no clean monotone
    rule linking a single constraint axis to BO's advantage — the interaction is complex.

14. **Reproducibility.** All code (R, breedSimulatR + mlrMBO) and the exact package versions (renv.lock) are in
    the authors' GitHub repo. The eight-scenario tables (Tables 1-2) are the paper's only numeric results tables;
    the remaining evidence is graphical (Figs 2-8) plus supplementary boxplots/ECDFs for all scenarios.

15. **Take-home for AI4B.** This case tests an AI4B "optimiser-of-the-scheme" mode: given a simulator, fixed
    constraints and a small evaluation budget, propose scheme parameters that maximise a noisy objective, and beat
    a random-search baseline. The scientifically important message is that the *optimal* scheme parameters are
    constraint-dependent (no universal setting), so an AI4B agent should re-optimise per scenario rather than
    apply a memorised rule — and a model-based (surrogate) search is measurably more sample-efficient than random
    proposals for this task.

## Category / difficulty (reviewer note)
- AI4B category: **B** (parameter/allocation optimisation of the scheme itself, under fixed constraints; also a
  meta-comparison of optimisation strategies).
- Difficulty: **Complex** (black-box optimisation over a 4-D continuous space, stochastic objective, 8-scenario
  factorial, surrogate-model vs random-search comparison, constraint-dependent optima). Distinct engine
  (breedSimulatR) and a same-method AlphaSimR companion (Jannink 2023) make this a good cross-engine control.
