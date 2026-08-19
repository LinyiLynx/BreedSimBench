# Reference summary (reviewer-only) — MoBPS_Pook2026_ebv_strategy

**Paper:** Pook T, Hassanpour A, Niehoff T, Calus MPL. "Strategies to improve on
selection based on estimated breeding values." *Genetics Selection Evolution* (2026)
58:13. DOI 10.1186/s12711-026-01034-z. PMC12922190. CC BY 4.0.

This file contains the ANSWERS (author findings, recommendation and trade-offs) that are
deliberately withheld from the model-input package. All numeric values are also in
`candidate_results.csv`; figure locations are in `result_sources.md`.

## Baseline (straight EBV truncation) — reference point
1. After 50 generations the baseline reaches **26.2 gSD** of long-term genetic gain.
2. Inbreeding rises from **0.056 (gen 1) to 0.680 (gen 50)**, ~**1.5%/generation**.
3. Genetic diversity is heavily depleted: SD of true genetic values falls to **28.9%**
   of the initial population; **64.0% of SNPs** and **74.5% of QTL** are fixed by gen 50.
   Straight EBV selection is the short-term-greedy reference against which every other
   strategy is measured.

## Individual strategies (relative to EBV truncation)
4. **Allele-frequency weighting.** The theoretical-optimal p^-1 weighting only beats EBV
   selection on long-term gain after ~30 generations (≈75 years in dairy) — impractical.
   A **moderate p^-1/3** upweighting gives higher long-term gain (~+0.23–0.41 gSD, up to
   +1.6%) **without short-term loss** and reduces inbreeding (~−6% to −16%). Overall the
   standalone effect of allele weighting is **modest** compared with other levers.
5. **Average kinship in the selection index.** Adding penalised average kinship to the
   top individuals (index weight ~17.5%) gives **+1.11 gSD (+4.3%)** with inbreeding
   **−15.8%** and **no short-term loss** — performance essentially equivalent to OCS at a
   0.43%/gen male inbreeding constraint, but simpler and cheaper to run.
6. **OCS.** optiSel (≤0.5% male inbreeding rate) gives ~**+0.59 gSD (+2.3%)**, inbreeding
   **−10%**. AlphaMate at **angle 30°** gives **+1.17 gSD (+4.5%)** with inbreeding
   **−26.2%** but a small short-term loss (~−1.8%); **angle 15°** gives +0.80 gSD with
   **no** short-term loss. OCS is the most flexible lever because relaxing the constraint
   buys short-term gain.
7. **Mendelian sampling variance (MSV).** In this design MSV-based selection gave **no
   benefit** (slightly worse). Reasons: selection proportions were high (8% M / 20% F,
   vs the ≤5% where MSV helps), no assortative mating was used, and MSV prediction
   accuracy was low (**0.17**, rising to 0.30 with a 6-generation training set; EBV
   accuracy was 0.53, rising to 0.58). Marked NOT_AVAILABLE where only qualitative.
8. **Avoiding related matings.** Avoiding a share of high-expected-inbreeding matings
   (50%-quantile threshold) gives **+0.90 gSD (+3.4%)**, inbreeding **−15.5%**, with very
   limited downside. Avoiding only full-/half-sib matings gives smaller gains
   (~+0.27 gSD, −7.3% inbreeding). Conceptually promotes novel haplotypes without relying
   on noisy SNP-effect estimates.
9. **Reducing selection proportion.** A 30% reduction raises short-term gain (**+1.01 gSD,
   +10%** at gen 15) but at **+42% inbreeding**. The key elasticity: a **1% increase in
   short-term gain via selection proportion costs 4–5% more inbreeding**.

## Combined (jointly optimised) strategy — the main result
10. An **evolutionary algorithm** (9 parameters, Table 1; target function eq. 11) tuned a
    **combination** of levers. The combined strategy **substantially outperformed every
    single strategy**:
    - Long-term-focused target: **+1.34 gSD (+5.1%)** long-term gain with inbreeding
      **−0.232 (−37.3%)**.
    - Short-term-focused target: **+1.33 gSD (+5.1%)** long-term gain, inbreeding
      **−10.3%**, and **+31.1%** first-generation gain.
    - On the target-function scale the combined optima scored **1.96 / 2.37** vs the best
      single strategy's **1.15 / 1.30**.
    The chosen combined optima both included a **moderate p^-1/3 allele weighting**,
    kinship management, avoidance of related matings, and **lower selection proportions**
    — yet still ended at **lower** inbreeding than the baseline. Even with lower selection
    proportions, the combination beat EBV truncation on both axes.

## Author recommendation (the withheld "answer")
11. **No single strategy is sufficient; efficient management of gain vs diversity requires
    COMBINING approaches.** For a company that wants long-term sustainability, combine a
    moderate allele-frequency weighting (p^-1/3) with OCS or (equivalently and more
    simply) average-kinship-in-index, plus avoidance of high-kinship matings, and reduce
    selection proportions to hit a target inbreeding rate.
12. **Most efficient single lever:** either OCS or average-kinship-in-index — they cut
    inbreeding ~10–26% at little or no short-term cost, and are equivalent when made
    comparable at the same inbreeding rate. Average-kinship-in-index is favoured
    practically (a single numeric score per candidate, computationally light).
13. **Critique of the gain/inbreeding ratio:** the authors warn this ratio should **not**
    be the sole long-term-efficiency metric over a fixed horizon, because it inherently
    favours low-gain/low-inbreeding strategies. Fairer comparison: adjust selection
    proportions so strategies share a similar inbreeding rate, then compare gain. The
    ratio remains a useful *complementary* metric for short-generation species (e.g.
    black soldier fly) that can rapidly deplete diversity.

## Practical caveats noted by the authors
14. Evolutionary optimisation is expensive (**100 iterations, 30,700 simulations**) and
    needs an explicit target function; defining weights for inbreeding/diversity is hard.
    Pragmatic approach: try several target functions and compare the resulting optima.
    AlphaMate and MSV were excluded from the pipeline for computational reasons. The
    optima are good solutions in the explored search space, not proven global optima.

## Category / difficulty (reviewer note)
- **AI4B category: B/C.** Multi-lever strategy selection with an explicit short-vs-long-
  term / gain-vs-diversity trade-off and a joint-optimisation layer.
- **Difficulty: Complex.** Seven strategy families plus an evolutionary-algorithm
  combination; the correct answer is a *combination* with a nuanced trade-off critique,
  not a single winner. Code is public (MoBPS + Evolutionary_Snakemake; analysis scripts
  in Additional Files 15–16).
