# Case Overview — MoBPS_Buttgen2025_layer_genotyping

**Case name:** Genotyping and selection strategies for a laying-hen breeding program
(genomic vs pedigree vs phenotypic female evaluation, generation-interval shortening,
genotyping proportion, and optimum-contribution selection) optimized for sustainable
genetic gain (ΔG/ΔF).

**Simulation software:** MoBPS (Modular Breeding Program Simulator; Pook et al. 2020) via
the MoBPSweb web interface; optimum-contribution selection performed with the optiSel R
package (Wellmann 2019, method = "min.sKin").

**Species:** Laying hen / chicken (*Gallus gallus*), commercial layer line (breeding program
structured after Sitzenstock et al. 2013).

**Breeding program type:** Closed nucleus layer breeding program with a multi-trait economic
selection index; overlapping cycles; genomic and pedigree-based breeding-value estimation;
sex-limited (laying/egg) traits so males are unphenotyped.

**Decision variable:** A coordinated design choice across **four levers** — (1) generation-
interval structure {63 wk both sexes / 31.5 wk MALES ONLY via two time-shifted subpopulations /
31.5 wk both sexes}; (2) female selection method {phenotype / pedigree-BLUP / ssGBLUP / GBLUP};
(3) genotyping strategy {male candidates only / + selected females / + equal number of random
females / all animals}; (4) inbreeding management {OCS on/off; female-candidate number full vs
halved under limited housing}.

**Candidate levels:** 18 scenarios enumerated in Table 2 (the factorial combination of the four
levers actually simulated).

**Primary metric:** Ratio of genetic gain to rate of inbreeding, **ΔG/ΔF** (sustainability of a
closed breeding program), measured over 63→630 weeks.

**Secondary metrics:** Genetic gain ΔG (economic-index units); rate of inbreeding per year ΔF
(IBD-based); EBV selection accuracy (correlation of true vs estimated breeding value, or vs
phenotype for phenotypic selection); statistical significance of scenario differences
(two-sample t-test).

**Input images:** 2 — `image_01.png` (Fig. 1: breeding scheme for 63-wk and halved 31.5-wk
generation intervals) and `image_02.png` (Fig. 2: two-time-shifted-subpopulation scheme for
male-only interval shortening). Both are scheme diagrams showing cohort counts only (founders,
cohort sizes, selected numbers); no outcome values.

**Input completeness:** High. Engine, founder population, genome/QTL model, 9-trait economic
index, baseline scheme with cohort sizes, the full 4-lever / 18-scenario design space, and all
evaluation-metric definitions are specified. The 18 scenario JSON scheme files are available as
Additional file 1 (Input files S1-S18) for exact reproduction in MoBPSweb.

**Literature result completeness:** High for relative comparisons. All scenario-to-scenario
changes in ΔG, ΔF, and ΔG/ΔF are reported as exact percentages with p-values; EBV accuracies are
tabulated with SE (Table 3). Absolute ΔG / ΔF / ΔG/ΔF values are graphical only (Figs 3-6
boxplots, medians as dots) — no absolute-value table — and are recorded as NOT_AVAILABLE in the
results CSV with the boxplot figures cited.

**Code availability:** Engine open source — MoBPS (https://github.com/tpook92/MoBPS), MoBPSweb
(www.mobps.de), optiSel (CRAN). All 18 scenario input JSON files provided as Additional file 1;
significance-test p-values (Table S1) as Additional file 2. No separate analysis-script
repository is required beyond the scenario files.

**Closest current AI4B template:** Multi-lever breeding-program design optimization with a
two-objective (gain vs inbreeding) sustainability criterion. Closest built cases: the MoBPS
resource-allocation / kernel-optimization cases (Hassanpour2024, Hassanpour2023) and the layer/
generation-interval framing shares structure with genomic-selection scheme-comparison cases; but
the explicit ΔG/ΔF sustainability objective across four interacting levers goes beyond a
single-variable template.

**AI4B category (A/B/C):** B/C. Coordinated multi-lever design search (4 levers, 18 scenarios)
evaluated on a composite sustainability ratio rather than a single scalar objective.

**Difficulty:** Complex. Requires reasoning about interacting trade-offs (gain vs inbreeding),
sex-limited traits, generation-interval-vs-accuracy coupling, diminishing genotyping returns,
housing/budget constraints, and the added value of OCS.

**Main value for AI4B:** A realistic layer-breeding decision problem that tests whether the agent
can (a) optimize a **ratio** objective (ΔG/ΔF) rather than raw gain, (b) recognize that
pedigree-BLUP female selection and shortening the interval for both sexes buy gain at an
inbreeding cost that hurts sustainability, (c) prefer genomic female evaluation + a male-only
shortened interval + OCS, and (d) adapt the recommendation under housing or genotyping-budget
constraints. Rich, exactly-quantified trade-offs make it a strong scoring case.

---

## Missing information

- **Absolute ΔG, ΔF, and ΔG/ΔF values per scenario** are not tabulated; only relative percentage
  changes (text) and boxplot medians (Figs 3-6) are given. Recorded as NOT_AVAILABLE in the CSV.
- **Exact per-scenario absolute EBV accuracies** are given only for the scenarios shown in Table 3
  (not all 18); accuracies for the remaining scenarios are not individually reported.
- **Economic cost figures** (genotyping cost per animal, housing cost) are discussed qualitatively;
  no explicit cost model or currency values are provided, so a true economic optimization is
  flagged by the authors as future work rather than solved here.
- **Trait-level breakdowns** of gain are not reported; results are on the aggregate economic index.
- The Sitzenstock et al. (2013) trait parameters (heritabilities, SD, correlations, economic
  weights) are referenced via Table 1; the underlying real-line data are not distributed.
