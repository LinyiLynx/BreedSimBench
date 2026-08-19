# Reference summary — QMSim_Su2022_goat_gs (Part B / reviewer only)

**Source:** Yan X, et al. "Accuracy of Genomic Selection for Important Economic Traits of
Cashmere and Meat Goats Assessed by Simulation Study." *Frontiers in Veterinary Science*,
2022; 9: 770539. DOI: 10.3389/fvets.2022.770539 · PMCID: PMC8966406 · License: CC BY.

This file contains the RESULTS and RECOMMENDATIONS deliberately withheld from the model-
input package. It is the reviewer's ground truth for scoring the AI4B agent's answer.

## What the study did

1. Stochastic simulation (QMSim) of a Chinese cashmere/meat goat population (29 autosomes,
   2922 cM), to decide how to configure a genomic-selection (GS) programme cheaply while
   keeping genomic-breeding-value (GEBV) accuracy high. GEBV accuracy = correlation
   between predicted and realized phenotype in a fixed 1000-animal validation set (3
   replicates), predicted with BGLR/HIBLUP.

2. Two traits with contrasting heritability: fibre diameter (FD, medium, h2 = 0.34) and
   live body weight (LBW, low, h2 = 0.11).

3. Four design factors, each varied while the others were held at a reference level, and
   each crossed with six prediction models (GBLUP, ssGBLUP, BayesA, BayesB, BRR, BL):
   - marker density panel: 15K / 30K / 45K / 60K (Table 3);
   - reference population size: 500 / 1000 / 1500 / 2000 / 3000 (Tables 4 [FD], 5 [LBW]);
   - number of QTLs: 50 / 100 / 150 (Table 6);
   - buck (male:female) ratio in the reference population, 6 levels (Tables 9 [FD], 10
     [LBW]).

## Headline results (withheld from model input)

4. **Marker density (Table 3, Figure 2).** Accuracy generally increased from 15K to 45K
   for both traits. 45K was the best/plateau point: for FD, 45K was significantly higher
   than 15K/30K and not significantly different from 60K; for LBW, 45K was clearly higher
   than 15K/30K AND higher than 60K (i.e. 60K accuracy for LBW was significantly LOWER than
   45K). Under the best density, BayesB reached ~0.667 (FD) and ~0.527 (LBW). => A **medium
   45K panel** is enough; denser 60K does not help (and hurts LBW).

5. **Reference population size (Tables 4-5, Figure 3).** Accuracy rose with size; sizes of
   1500, 2000, 3000 were significantly higher than smaller sizes. Increasing from 500 to
   3000 raised accuracy by ~15% (FD) and ~20% (LBW). The authors identify **1500** as the
   size that achieves the significant genetic progress (diminishing returns above it).

6. **Number of QTLs (Table 6, Figure 4).** For FD, accuracy was best at **50** QTLs (a
   dip-then-rise pattern); for LBW, accuracy was best at **100** QTLs (rise-then-dip). GBLUP
   was less sensitive to QTL number than the Bayesian methods; both traits behaved as if
   controlled by minor genes.

7. **Buck (sex) ratio (Tables 9-10, Figure 5).** Accuracy rose then plateaued as bucks
   increased; there was no significant improvement beyond ~200 bucks. The single highest
   values were: FD at **400M+1100F** (accuracy ~0.7091, ssGBLUP) and LBW at **100M+1400F**
   (accuracy ~0.5821, ssGBLUP).

8. **Prediction model.** ssGBLUP generally gave the highest accuracy for both FD and LBW,
   and was also computationally efficient relative to the Bayesian methods; the authors
   favour it. BayesB was the best of the non-single-step methods in several settings.

9. **Heritability effect.** GEBV accuracy for the medium-heritability trait (FD) was
   consistently higher than for the low-heritability trait (LBW).

## Recommended configuration (the withheld "answer")

10. The authors' recommended GS setup for goats:
    - **Marker density:** medium panel (**45K**) — reliable accuracy at lower genotyping
      cost; denser 60K does not improve accuracy and reduces it for LBW.
    - **Reference population size:** **1500** (point of significant genetic progress /
      diminishing returns).
    - **Buck ratio:** more bucks help only up to ~**200**; beyond that no significant gain
      (single best cells: FD 400M+1100F; LBW 100M+1400F).
    - **Assumed number of QTLs:** best at **50** for FD and **100** for LBW (minor-gene
      architecture).
    - **Prediction model:** **ssGBLUP** (highest accuracy for both traits and
      computationally efficient).

## Category / difficulty (reviewer note)

- **AI4B category:** C — multi-factor configuration/optimisation with a cost trade-off and
  trait-dependent answers; the agent must reason about plateaus and diminishing returns,
  not just pick a single number.
- **Difficulty:** Complex — five interacting design choices, two traits with different
  heritability, six models, and answers that differ between traits (e.g. QTL number, buck
  ratio) and are non-monotonic (60K worse than 45K for LBW).
- **Code availability:** QMSim, BGLR and HIBLUP are public tools; no author-specific
  simulation script or parameter file is provided. Data-availability statement: results
  are in the article/supplementary; no external data repository (simulation study).
