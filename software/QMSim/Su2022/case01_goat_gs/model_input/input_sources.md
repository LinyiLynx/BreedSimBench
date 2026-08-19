# Input sources — QMSim_Su2022_goat_gs (Part A / model input)

Documents where every element of the model-input package (`prompt.txt`, `context.txt`,
`optimization_task.json`, `image_01_gs_scheme.png`) came from in the source article, and
confirms no result, ranking, or recommendation was leaked into Part A.

## Source article

- Yan X, Zhang T, Liu L, Yu Y, Yang G, Han Y, Gong G, Wang F, Zhang L, Liu H, Li W, Yan X,
  Mao H, Li Y, Du C, Li J, Zhang Y, Wang R, Lv Q, Wang Z, Zhang J, Liu Z, Wang Z, Su R.
  "Accuracy of Genomic Selection for Important Economic Traits of Cashmere and Meat Goats
  Assessed by Simulation Study."
- Frontiers in Veterinary Science, 2022; 9: 770539.
- DOI: 10.3389/fvets.2022.770539 · PMCID: PMC8966406.
- License: CC BY (open access, reuse with attribution).
- Full text (13 pp) read from `source/paper.pdf`.

## Provenance of model-input content

| Model-input element | Source location | Notes |
|---|---|---|
| Species, cashmere/meat goat, cost motivation | Abstract; Introduction | Framing only. |
| Simulation engine (QMSim); BGLR + HIBLUP for prediction | Methods, "Data Simulation" / models section | Engine/tools named. |
| Historical population (5000 gens size 1000; 500 gens expanding 1000->3000) | Methods, "Data Simulation" | Structural parameters only. |
| Expansion + recent population (founders, offspring/dam, culling rates, selection direction) | Methods, "Data Simulation" | Design parameters only. |
| Genome (29 autosomes, 2922 cM; gamma shape 0.40; mutation 9.4e-6; interference 5.0) | Methods, "Data Simulation" | Simulation set-up only. |
| Traits FD (h2=0.34) and LBW (h2=0.11) | Methods, "Data Simulation" | Trait definitions only. |
| Reference/validation sampling (gens 2-7 / 8-10; 3 replicates; validation 1000) | Methods, "Reference and Validation Sets" | Design parameters only. |
| Candidate marker densities 15K/30K/45K/60K | Methods, "Data Simulation" | Candidate levels only. |
| Candidate reference sizes 500/1000/1500/2000/3000 | Methods, "Reference and Validation Sets" | Candidate levels only. |
| Candidate QTL numbers 50/100/150 | Methods, "Data Simulation" | Candidate levels only. |
| Buck ratio 6 levels (100M+1400F ... 1500M) | Methods (GLM factors) / Tables 9-10 labels | Candidate levels only. |
| Six prediction models (GBLUP, ssGBLUP, BayesA, BayesB, BRR, BL) + definitions | Methods, models section | Method definitions only. |
| GEBV accuracy definition (correlation predicted vs realized phenotype) | Methods, "Accuracy of GEBV" | Metric definition only. |
| GLM + Duncan multiple-comparison analysis | Methods (GLM/SAS) | Analysis description only. |
| `image_01_gs_scheme.png` (= paper Figure 1, GS scheme) | Figure 1 | Workflow schematic; see note below. |

## Input images

- `image_01_gs_scheme.png` = the article's Figure 1 ("Genomic selection scheme"). It is a
  WORKFLOW SCHEMATIC showing the design only: reference population (with the candidate
  reference sizes 500/1000/1500/2000/3000, generations 2-7), the prediction equation
  (GEBV = sum of SNP effects), the validation population (size 1000, generations 8-10),
  and "selected breeders". It contains NO accuracy values, NO comparison between factor
  levels, and NO indication of which configuration is best. Every number shown on it
  (candidate reference sizes, validation size, generation ranges) is a design parameter
  already stated in `context.txt`/`optimization_task.json`. It is therefore safe for the
  model-input package.
- The four RESULT figures (Figures 2-5: accuracy vs marker density, vs reference size, vs
  number of QTLs, vs buck ratio) are reserved for the reviewer (Part B) package only.

## Leak-avoidance confirmation

The model-input package contains ONLY task framing, the population/genome/design set-up,
the candidate factor levels, the model definitions, and the design schematic. The
following CATEGORIES of information were deliberately EXCLUDED from Part A and appear only
in the reviewer package (Part B). They are named here by category only - no accuracy
values, directions, rankings, or recommendation text are reproduced in this file:

- GEBV accuracy values for any marker density, reference size, QTL number, buck ratio, or
  prediction model (for either trait).
- Which marker density, reference size, buck ratio, QTL number, or model gave the highest
  accuracy for FD or for LBW.
- The plateau/decline behaviour of accuracy with each factor (i.e. the specific level
  beyond which accuracy stops improving or drops).
- Any statement of the optimal / recommended configuration or of which model was best.
- The analysis-of-variance significance results (which factors significantly affected
  accuracy).

These excluded categories are exactly what the AI4B agent is asked to reason toward in
`prompt.txt`; providing them would leak the answer.
