# Reference summary (reviewer-only) — XSim_Kerr2004_forest_hybrid

**Decision/results source:** R. J. Kerr, M. J. Dieters, B. Tier (with H. S. Dungey) (2004). "Simulation of
the comparative gains from four different hybrid tree breeding strategies." *Canadian Journal of Forest
Research* 34(1): 209-220. DOI: 10.1139/x03-180.
**Companion methods paper (software):** Kerr et al. (2004), *Can. J. For. Res.* 34(1): 195-208, DOI
10.1139/x03-181 ("Simulation of hybrid forest tree breeding strategies" — describes the bespoke XSIM simulator).

> Reviewer-only: contains the study's ranking, recommendation, and genetic-condition dependence. Must never
> be merged into the model-input package. Built from the ABSTRACT (full text is non-open-access, not on disk).

## What the study did
Used a bespoke stochastic forest-tree breeding simulator (XSIM) to simulate two related outcrossing tree
species and their interspecific hybrid, with a settable genetic correlation between pure-species and hybrid
performance and a variable additive/dominance(/epistatic) variance partition. Four hybrid-breeding strategies
were compared for cost-effective genetic gain per unit time across a grid of genetic structures.

## Decision variable and candidate levels
Hybrid breeding strategy: **RRS** (conventional reciprocal recurrent selection), **RRS-SF** (RRS with forward
selection, ~half generation interval), **SYN** (synthetic species), **PSS** (pure-species selection).

## Key findings (reviewer-only; qualitative — the abstract does not give per-strategy numbers)
1. **SYN (synthetic-species) was the most cost-effective strategy across the WIDEST range of genetic
   structures.** Its advantage was greatest where **dominance variance was lower** and where the
   **pure-species<->hybrid genetic correlations were positive (>0) in both species**.
2. **Where SYN was not the most cost-effective, RRS-SF was the best (fallback) option** — its shortened
   generation interval (via forward selection) drives higher gain per unit time than conventional RRS.
3. The **ranking of the four strategies depends on the genetic architecture** (the additive:dominance split
   and the pure<->hybrid correlations); there is no single global winner independent of genetic structure.
4. Conventional **RRS** and **PSS** were generally less cost-effective than SYN / RRS-SF over most of the
   explored genetic-structure space.

## Authors' recommendation / conclusion
Choose the **synthetic-species (SYN)** strategy for hybrid improvement across most genetic architectures,
particularly when non-additive (dominance) variance is limited and pure-species performance is positively
correlated with hybrid performance in both species; where those conditions do not hold, fall back to
**RRS with forward selection (RRS-SF)** to exploit the shorter generation interval.

## Expected AI4B behaviour for this case
A correct answer should (a) recognize that the preferred strategy is CONDITIONAL on genetic structure, not a
single winner; (b) identify SYN as preferred over the widest range (favoured by low dominance variance and
positive pure<->hybrid correlations in both species); (c) identify RRS-SF as the fallback where SYN is not
cost-effective; and (d) articulate the trade-off between generation-interval shortening (RRS-SF) and
capturing available variance (SYN), and why gains must be compared per unit time and cost rather than per cycle.

---
**AI4B category:** C — the answer is a genetic-structure-CONDITIONAL policy (a mapping from architecture to
preferred strategy plus a fallback), not a single scalar winner; requires reasoning about how the ranking
shifts across a multi-dimensional scenario space.
**Difficulty:** Hard — conditional/interaction reasoning across correlation and variance-partition axes,
per-unit-time cost-effectiveness, and a non-additive-variance-dependent winner; compounded by the source
being abstract-only (quantitative detail withheld in the paywalled full text).
