# Case overview — QMSim_Zhao2023_pig_mating

- **Case name:** Genomic mating schemes for pig improvement — genetic gain vs inbreeding (Zhao et al. 2023)
- **Simulation software:** QMSim (historical/foundation + reference population simulation); downstream selection, mate allocation and evaluation scripted in R (rrBLUP, optiSel, TrainSel, BayesB)
- **Species:** Pig (Sus scrofa) — simulated population + empirical purebred Large White validation
- **Breeding program type:** Nucleus genomic-selection breeding scheme, discrete non-overlapping generations; genomic mating (optimal mate allocation) applied after genomic selection of parents
- **Decision variable:** Which mating scheme to apply to the genomically selected parents
- **Candidate levels:** 7 mating schemes — RAND (random), P_ASSORT (positive assortative), N_ASSORT (negative assortative), GM_G_Gain, GM_G_Inb, GM_GROH_Gain, GM_GROH_Inb (the four GM variants = {gain-focused, inbreeding-focused} x {SNP-based G, ROH-based G_ROH}); explored across heritabilities 0.1/0.3/0.5
- **Primary metric:** Rate of genetic gain dG (per-generation increase in mean GEBV over gen 1-5) AND rate of inbreeding dF (1 - exp(slope of ln(1-F) on generation))
- **Secondary metrics:** Mean GEBV per generation; mean pedigree inbreeding F_ped per generation; SNP-based inbreeding F_GRM
- **Input images:** 1 — image_01_breeding_scheme.png (paper Fig. 1 workflow schematic; design-only, leak-free)
- **Input completeness:** High — genome parameters (Table 1), trait/heritability settings, full definitions of all 7 schemes, GM objective + TrainSel settings, selection structure, evaluation criteria, and assumptions are all specified in the article.
- **Literature result completeness:** High — Table 2 (simulation dG/dF, 7 schemes x 3 h2, mean +/- SD, 5 reps) and Table 3 (empirical Large White mean GEBV / F_ped) give all headline numbers; Figs 2-5 give trajectories/frontier. 56 result rows, all REPORTED_EXACT.
- **Code availability:** No public repository provided by the authors (analysis scripted in R; standard packages named: rrBLUP, optiSel, TrainSel; genomic prediction via BayesB). Simulation engine QMSim is public.
- **Closest current AI4B template:** OCS / optimal-contribution + mate-allocation trade-off cases (gain-vs-inbreeding balance); related to QMSim_Zhao2024_selection_mating (same first author, selection x mating combinations with OCS) and to the MoBPS OCS-style cases.
- **AI4B category (A/B/C):** C — multi-factor mate-allocation optimization with a dual (gain vs inbreeding) objective and a Pareto-style answer set.
- **Difficulty:** Complex — 7 schemes x 3 heritabilities x 2 relationship matrices, dual objectives, empirical validation, and a trade-off (not single-winner) conclusion.
- **Main value for AI4B:** Tests whether the agent can reason about genomic mating / optimal mate allocation after genomic selection, choose an appropriate relationship matrix (SNP vs ROH), balance genetic gain against inbreeding, and recognize that the answer is a trade-off frontier rather than one dominant scheme. Complements the selection-focused cases with a mating-focused decision.

## Missing information
- Exact random-number seeds are not reported (5 replicates; seed values not given).
- The empirical Large White dataset (genotypes/pedigree) is not publicly released with the paper.
- No public code repository; R scripts are described but not archived.
- Table 2 reports dG/dF as mean +/- SD over 5 replicates but does not report standard errors or CIs (SE/CI columns left blank in candidate_results.csv).
- The demographic/breeding structure "followed a previous study" (ref [25]); some historical-population details are inherited by citation rather than fully restated.
