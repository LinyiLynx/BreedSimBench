# Reference summary (reviewer-only) — CustomFramework_Zhang2023_rrs_hybrid

> Zhang Z, Wang L. *A simulation framework for reciprocal recurrent selection-based hybrid breeding
> under transparent and opaque simulators.* Front. Plant Sci. 2023;14:1174168.
> doi:10.3389/fpls.2023.1174168. PMC10333587. Open access (CC BY 4.0).

**This file contains the answer and is for reviewers only. Do NOT expose to the model.**

> **Engine:** custom, unnamed modular RRS simulation framework coded by the authors — **not
> simuPOP** (which the paper never mentions). Filed under the `CustomFramework` engine bucket.

## 1. What was compared
A factorial comparison of decision-making strategies in a **reciprocal recurrent selection (RRS)**
hybrid maize program (two heterotic pools A/B improved in parallel and crossed each cycle to give
hybrid progeny C). Factors:
- **Predictor** {perfect, phenotypic, Bayesian (BayesA/BGLR)}
- **Mating strategy** {adjacent, complementary}
- **Combining-ability criterion** {GCA = means of the cross GEBV matrix, SCA = maxima}
- **Simulator realism** {transparent = markers = phenotype-generating loci; opaque = markers see
  only part of the phenotype-generating loci}

24 experiments (2×3×2×2). Primary metric: genetic gain of the top-100 hybrid progeny C (average
ground-truth GEBV per cycle minus the cycle-0 baseline) over T = 6 RRS cycles, 100 replicates each.
A heritability sensitivity analysis varied H² ∈ {0.2, 0.5, 0.8} for the phenotypic/Bayesian settings.

## 2. Headline results (the answer)
The results are reported as GEBV / genetic-gain **trajectories in figures** (Figs 4–8) and as
qualitative rankings/interactions in the text; there is **no numeric results table** of gains
(Table 1 gives only the marker-count experimental setting).

1. **RRS works.** Average GEBVs of pools A, B and hybrid progeny C all increase over cycles, and C
   exceeds its parents in every experiment (Figs 4–5).
2. **Predictor ranking: perfect > Bayesian > phenotypic** (Fig 6). The perfect predictor is the
   upper bound; the Bayesian genomic predictor is clearly better than the phenotypic one — i.e.
   genomic prediction helps.
3. **Simulator realism matters a lot.** GEBV growth is **much greater under the transparent
   simulator than the opaque one**. Authors' key caution: *computational plant breeding is likely to
   overestimate breeding results* when a transparent simulator is assumed. They argue the **opaque
   simulator is the more realistic/appropriate** regime.
4. **GCA vs SCA interacts with predictor and simulator.**
   - Under the **transparent** simulator, SCA's advantage is limited mainly to the phenotypic
     predictor; GCA tends to benefit the phenotypic predictor.
   - Under the **opaque** simulator, **SCA improves the Bayesian predictor**, bringing it close to
     the perfect predictor — subtle selection/mating design pays off in the realistic regime.
5. **Heritability.** Higher H² **amplifies** the genetic gain of both the Bayesian and phenotypic
   predictors (Figs 7–8), all below the perfect-predictor bound. For the Bayesian predictor under
   the transparent simulator the H²=0.8 case initially leads but is overtaken after a few cycles.
6. **Overarching takeaway.** Even with imperfect genomic prediction, genomic selection and mating
   strategy still benefit hybrid breeding — motivating more sophisticated selection/mating
   algorithms, evaluated under opaque (realistic) simulators.

## 3. What a "recommended combination" looks like
For maximising realistic hybrid-progeny gain, the paper points toward **Bayesian genomic prediction
combined with SCA** (and appropriate mating) **evaluated under the opaque simulator**, since that is
where SCA lifts the Bayesian predictor toward the perfect-predictor bound. The perfect predictor is
an unattainable upper bound (it uses the true breeding value), so it is a benchmark rather than a
deployable choice.

## 4. Design setting (not a result)
Table 1 marker counts: transparent uses **1,000** loci for both phenotyping and decision-making;
opaque uses **10,000** loci for phenotyping and **1,000** for decision-making. This is part of the
experimental design and is placed in the model input; it is not an outcome.

---
### Category / difficulty (reviewer note)
AI4B category **B/C** (leaning C): a multi-factor factorial decision with several interacting axes
and a methodological caution (transparent-vs-opaque overestimation) rather than a single dominant
recommendation. Difficulty **Hard**: the engine is bespoke, results are qualitative/figure-based,
the "best" choice is conditional (depends on simulator realism and interacts with predictor), and
the case tests whether the agent recognises the transparent-simulator overestimation pitfall and
the value of SCA under realistic (opaque) conditions.
