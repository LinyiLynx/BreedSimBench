# Reference summary — QMSim_Zhao2024_selection_mating (Part B / reviewer only)

**Source:** Zhao Q, Liu H, Zhang Q, Qadri QR, Pan Y, Su G, Li P, Huang R. "Optimal
Combination of Different Selection and Mating Strategies on Exploiting Genetic Diversity
and Genetic Gain in Small Pig Conservation Populations." *Journal of Animal Breeding and
Genetics*, 2025; 142(4): 444-453. DOI: 10.1111/jbg.12917 · PMID: 39692266 · PMCID:
PMC12149481 · License: CC BY-NC.

This file contains the RESULTS, RANKINGS and RECOMMENDATIONS that were deliberately
withheld from the model-input package. It is the reviewer's ground truth for scoring the
AI4B agent's answer.

## What the study did

1. Stochastic simulation (QMSim v1.10) of a small-scale local pig **conservation**
   population; optimal-contribution scenarios allocate parental contributions with the
   **EVA** program. Single additive trait, h2 = 0.2, phenotypic variance 1. Genome: 18
   chromosomes x 100 cM, 2000 markers + 20 QTL per chromosome (360 QTL total), gamma QTL
   effects (shape 1.48). Historical population 2000 generations (size 200); base 12 sires
   + 120 dams; recent population evaluated over **20 discrete generations x 100
   replicates**.

2. Fully crossed design of **11 selection methods x 3 mating strategies = 33
   combinations**. Selection: Random, Truncation, six conventional within-family methods
   (SIREhalf-DAMfull, -DAMfullRandom, -DAMhalf, -DAMhalfRandom, -DAMtrunc, -DAMRandom),
   and three OCS methods (POCS, GOCS-0cM, GOCS-1cM). Mating: Random, MCPed (min-coancestry
   on pedigree), MCmarker (min-coancestry on genomic relationship, found by simulated
   annealing). OCS coancestry penalty reported at level p10 (omega range 1-100).

3. Outcomes measured at the 20th generation: rate of genetic gain (delta G, slope of true
   BV on generation), rate of inbreeding (delta F), and diversity metrics — expected and
   observed heterozygosity (He, Ho), effective number of alleles (Ae), proportion of
   polymorphic loci (M01/M05), additive genetic variance, and number of common ancestors.

## Headline results (withheld from model input)

4. **Rate of genetic gain (delta G) — Table 3.** Minimum-coancestry mating (MCmarker or
   MCPed) slightly INCREASED delta G relative to random mating, regardless of selection
   method. The largest RELATIVE increase in delta G from switching random -> MC mating was
   under Random selection (delta G rose from about 0.0013 to 0.0016, ~+26%); the largest
   ABSOLUTE increase was under SIREhalf-DAMfull (~0.242 -> ~0.279, ~+15%); the smallest was
   under SIREhalf-DAMtrunc (~0.301 -> ~0.308, ~+2%). Under truncation selection delta G rose
   from ~0.323 (random mating) to ~0.342 (MC mating). POCS gave higher delta G than the GOCS
   methods regardless of mating.

5. **Rate of inbreeding (delta F) — Table 4.** Truncation selection produced the HIGHEST
   delta F of all selection methods, especially with random mating (~0.036). Minimum-
   coancestry mating strongly reduced delta F under truncation selection — reduced by 56%
   (MCmarker) and 55% (MCPed) relative to random mating. Under the conventional
   within-family methods that retain equal offspring per family, the mating strategy made
   little difference to delta F.

6. **Additive genetic variance (Figure, gen 20).** Highest retained additive variance:
   **random selection + random mating**, followed by SIREhalf-DAMfullRandom + random mating.

7. **Number of common ancestors (Figure, gen 20).** Largest: **SIREhalf-DAMfull + random
   mating**, followed by SIREhalf-DAMfullRandom + random mating and the OCS methods with
   MCPed.

8. **Genetic diversity (He, Ho, Ae, M01/M05) (Figures, gen 20 + trend plots).** Highest
   diversity: **GOCS + MCmarker mating**. MCmarker mating gave Ho almost equal to random
   mating while improving other diversity measures.

## Recommendations / conclusions (the withheld "answer")

9. Objective-by-objective optimum reported by the authors:
   - **Maximise additive genetic variance:** random selection + random mating.
   - **Maximise number of common ancestors:** SIREhalf-DAMfull + random mating.
   - **Maximise genetic diversity (He/Ho/Ae/M01):** GOCS + MCmarker.
   - **Maximise genetic gain (delta G):** truncation selection + MCmarker (then POCS +
     MCmarker; then truncation + MCPed).
   - **Minimise rate of inbreeding (delta F):** SIREhalf-DAMfull + MCPed.

10. **Overall best-balance recommendation:** **GOCS + MCmarker** — the combination that
    maintains a high level of genetic diversity while achieving large genetic gain at the
    same time.

11. **Key interaction (practical take-home):** the mating strategy has a large effect on
    delta F under truncation selection but a small effect under the conventional
    within-family methods commonly used on pig conservation farms (where equal numbers of
    offspring per family are retained). So for typical conservation practice, the choice of
    mating strategy matters far less than the choice of selection method; mating strategy
    matters most when truncation selection is used. OCS scenarios showed smaller differences
    between mating strategies than traditional selection did.

## Category / difficulty (reviewer note)

- **AI4B category:** C (multi-objective optimisation / trade-off reasoning: the agent must
  reconcile competing objectives and interacting factors, not read off a single winner).
- **Difficulty:** Complex — 33 interacting combinations, several partly conflicting
  objectives, and a non-obvious "best-balance" answer that differs from every single-metric
  optimum.
- **Code availability:** QMSim and EVA are publicly available programs; no author-specific
  simulation script or parameter file was provided, and there is no data repository
  (simulation study only).
