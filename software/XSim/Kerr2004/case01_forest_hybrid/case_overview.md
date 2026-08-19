# Case overview — XSim_Kerr2004_forest_hybrid

- **Case name:** Choice of hybrid tree-breeding strategy across genetic architectures in a two-species forest program (XSIM, Kerr et al. 2004)
- **Simulation software:** Bespoke stochastic forest-tree breeding simulator "XSIM" (Kerr, Dieters, Tier et al., 2004), described in the companion methods paper (DOI 10.1139/x03-181). NOT the later (2015) "XSim" animal-breeding tool — the shared name is coincidental.
- **Species:** Two related outcrossing forest-tree species and their interspecific hybrid
- **Breeding program type:** Forest-tree hybrid breeding; comparison of reciprocal recurrent, synthetic, and pure-species selection strategies across genetic architectures
- **Decision variable:** Which hybrid breeding strategy to adopt
- **Candidate levels:** RRS (conventional reciprocal recurrent selection), RRS-SF (RRS with forward selection, ~half generation interval), SYN (synthetic-species strategy), PSS (pure-species selection)
- **Primary metric:** Cost-effective genetic gain per unit time (gain assessed relative to program time and cost)
- **Secondary metrics:** Genetic gain per breeding cycle; generation interval / time to achieve gain; sensitivity of the strategy ranking to the pure-species<->hybrid genetic correlation; sensitivity to the additive vs. dominance (non-additive) variance proportion
- **Input images:** None. The full text (and any figures) is non-open-access and not archived; no leak-free design/workflow schematic is available. `model_input/input_images/` is intentionally empty (documented in `input_sources.md`).
- **Input completeness:** Medium. The decision framing, engine, two-species+hybrid genetic model, settable pure<->hybrid correlation, additive/dominance variance partition, all four strategies, and the cost-effective-gain-per-time metric are specified from the abstract and companion methods paper. Fine-grained numeric design parameters (exact correlation levels, variance proportions, replicate counts, population sizes, generation counts) are NOT recoverable from the abstract — see "Missing information".
- **Literature result completeness:** Low (qualitative). The abstract gives the qualitative ranking, the genetic-condition dependence, and the recommendation/fallback, but no per-strategy numeric gains, figures, or the exact genetic-structure grid (all in the paywalled full text). Recorded NOT_AVAILABLE in `candidate_results.csv`.
- **Code availability:** No public code repository. XSIM is the authors' bespoke simulator, described in the companion methods paper (x03-181) but not distributed.
- **Closest current AI4B template:** Genetic-structure-conditional strategy selection (a mapping from genetic architecture to preferred breeding strategy plus a fallback) for a hybrid breeding program.
- **AI4B category:** C
- **Difficulty:** Hard
- **Main value for AI4B:** Exercises CONDITIONAL/interaction reasoning: the correct answer is not a single winner but a policy that maps the genetic architecture (additive:dominance split and pure<->hybrid correlations) to a preferred strategy, with an explicit fallback (RRS-SF) where the top choice (SYN) is not cost-effective. It also tests per-unit-time cost-effectiveness reasoning (generation-interval shortening vs. per-cycle accuracy) and the ability to reason about non-additive variance driving strategy choice — in a forest-tree (long-cycle, perennial) context distinct from the livestock/crop cases in the pool.

## Missing information
- **Full text is non-open-access and not archived on disk.** This case is built from the abstract and public descriptive information only. A full build would require manual archival of the paywalled PDF (DOI 10.1139/x03-180).
- **No quantitative per-strategy results:** the abstract does not provide numeric genetic-gain-per-time values, figures, or tables for the four strategies; these remain in the full text (recorded NOT_AVAILABLE).
- **Exact scenario grid not recoverable:** the specific pure-species<->hybrid correlation levels, additive:dominance:epistatic variance proportions, replicate counts, population/family sizes, and number of breeding cycles are not stated in the abstract.
- **DOI/paper disambiguation (resolved):** the build queue originally referenced DOI 10.1139/x03-181 (the methods/software paper, pp.195-208). The case was retargeted to DOI 10.1139/x03-180 (the results/decision paper, pp.209-220), which contains the four-strategy comparison and recommendation. The methods paper is cited only as the engine (XSIM) description.
- **Engine naming:** recorded as the bespoke "XSIM (Kerr et al. 2004)"; filed under the `XSim/` bucket for organizational consistency but explicitly distinguished from the unrelated 2015 "XSim" (Cheng et al.) in the manifest and input files.
