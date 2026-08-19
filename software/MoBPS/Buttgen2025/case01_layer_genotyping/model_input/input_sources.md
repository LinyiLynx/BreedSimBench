# Input Sources — MoBPS_Buttgen2025_layer_genotyping

Provenance of every element in the **model_input package** (Part A). This maps each
input artifact to its exact location in the source article and confirms that no
result, ranking, recommendation, or outcome value was carried into the model input.

Source article: Büttgen L, Simianer H, Pook T. *Analysis of different genotyping and
selection strategies in laying hen breeding programs.* Genetics Selection Evolution
(2025) 57:18. DOI 10.1186/s12711-025-00948-4. PMC11974122. Open Access (CC BY 4.0).

---

## Provenance table

| model_input artifact | Content | Source location in article | Notes |
|---|---|---|---|
| `prompt.txt` | Task statement: choose a coordinated layer breeding-program design (4 levers) that maximizes genetic gain per year at low inbreeding | Synthesized from Background (p1-2) + Aims (p3, end of Introduction) + Simulated scenarios (p5-7, Table 2) | Task framing only; no target values or winning design named |
| `context.txt` — simulation engine | MoBPS (Pook et al. 2020) via MoBPSweb; OCS via optiSel (Wellmann 2019, method="min.sKin") | Methods → Simulations (p3); OCS integration (p6) | Method description |
| `context.txt` — founder population & genome | 5,500 F / 800 M initial from 1,000 F × 200 M unrelated founders (10 gen random mating); 50,000 SNPs (Affymetrix 600K subset); 1,000 additive QTL/trait, Gaussian effects | Methods → Simulations, Founder population and genome (p3-4) | Design parameters |
| `context.txt` — traits & index | 9 traits (laying performance in 4 periods, egg weight, feed consumption, egg shell strength, hatchability, mortality); multi-trait economic index; Sitzenstock et al. (2013) weights/heritabilities/correlations; males unphenotyped (sex-limited); females phenotyped at 51 wk (pre-selection) and up to 72 wk (next cycle) | Methods → Simulations, Traits (p3-4); Table 1 (trait parameters) | Trait model; Table 1 holds heritabilities/SD/correlations/economic weights (design inputs, not results) |
| `context.txt` — baseline scheme | Reference generation interval 63 wk; 60 M selected from 800, 600 F from 5,500; two-time-shifted-subpopulation structure for male-only short GI; training on last 3 cycles | Methods → Breeding program (p4-5); Figs 1-2 | Structure/design |
| `context.txt` — design space (18 scenarios) | 4 levers: (1) generation-interval structure {63 wk both / 31.5 wk males-only via 2 subpops / 31.5 wk both}; (2) female selection {phenotype / pedigree-BLUP / ssGBLUP / GBLUP}; (3) genotyping {males only 800 / +selected 600 F / +600 random F / all up to 5,500 = 18,900/gen}; (4) inbreeding management {OCS on/off; female candidates full vs halved} | Methods → Simulated scenarios (p5-7); **Table 2** (full 18-scenario enumeration) | Table 2 is the design matrix (scenario definitions), not outcomes |
| `context.txt` — evaluation metrics | dG (economic index gain, 63→630 wk), dF (IBD inbreeding per year), dG/dF sustainability ratio (primary), EBV accuracy; 630-wk horizon; 20 sims/scenario; two-sample t-test | Methods → Simulations (metrics, p6-7); Results framing (p7) | Metric definitions only |
| `image_01.png` | Fig. 1 — breeding scheme for 63-wk generation interval (panel a) and halved 31.5-wk interval (panel b) | Fig. 1 (p5 region) | Scheme diagram. Cohort counts only: FounderF 1000 / FounderM 200 / F0 5500 / M0 800 / F selected 600 / M selected 60. No outcome values. |
| `image_02.png` | Fig. 2 — two-time-shifted-subpopulation scheme for halving the generation interval on the male side | Fig. 2 (p5 region) | Scheme diagram. Cohort counts only: per subpopulation 2,750 F / 400 M / 300 selected F / 30 selected M. No outcome values. |
| `optimization_task.json` | Machine-readable restatement of the task: objective, decision variable, candidate options, selection strategies, metrics, trait, species, engine, horizon, replication, scenario_count=18, scenario definitions, constraints/assumptions, expected output | Synthesized from Methods (p3-7), Table 2 | Structured task spec; no results |

---

## Leak-avoidance confirmation

The following categories of information were present in the source article but were
**deliberately EXCLUDED** from the model_input package. All of them live only in the
Literature Reference package (Part B, reviewer-only):

- **All genetic-gain (dG) values** — absolute economic-index gains and all relative
  percentage changes between scenarios.
- **All inbreeding-rate (dF) values** — absolute rates and all relative percentage changes.
- **All dG/dF sustainability-ratio values** — absolute ratios and all relative percentage
  changes (this is the primary comparison criterion, so it is the most sensitive to leak).
- **All EBV selection-accuracy values** (Table 3 male/female accuracies with SE).
- **The identity of the best / recommended design(s)** across the four levers, including
  which generation-interval structure, female selection method, genotyping level, and OCS
  choice the authors conclude is most sustainable.
- **The direction of every trade-off outcome** (e.g. which lever raises inbreeding more than
  gain), stated as a realized result rather than as an a-priori possibility.
- **Figures 3-6** — the two-dimensional ΔG-vs-ΔF boxplots showing the outcome distributions
  per scenario. Only the two scheme diagrams (Figs 1-2, structure only) are in model_input.
- **Table S1** (Additional file 2) — the p-values of the two-sample significance tests
  between scenarios.

Confirmed leak-free by automated leak check (`leakcheck.py`) plus targeted grep for the
specific headline values and winner-words; see the case-level QC record.
