# Reference Summary — MoBPS_Buttgen2025_layer_genotyping (REVIEWER ONLY)

> **Part B — Literature Reference Package.** Contains the full published results,
> the authors' recommended design, and the trade-offs. NOT to be shown to the AI4B
> agent during a test run. Use to score the agent's answer.

**Source:** Büttgen L, Simianer H, Pook T. *Analysis of different genotyping and
selection strategies in laying hen breeding programs.* Genet Sel Evol (2025) 57:18.
DOI 10.1186/s12711-025-00948-4. PMC11974122. CC BY 4.0 (Open Access).

**Engine:** MoBPS (Pook et al. 2020) via MoBPSweb; OCS via optiSel (min.sKin).
**System:** commercial laying-hen (chicken) breeding program after Sitzenstock et al. (2013).
**Design:** 18 scenarios (Table 2) crossing 4 decision levers; 20 simulations/scenario;
630-week horizon; two-sample t-test for scenario differences.
**Primary criterion:** ratio of genetic gain to inbreeding, **ΔG/ΔF** (sustainability of a
closed breeding program). Secondary: ΔG (economic-index gain), ΔF (IBD inbreeding/year),
EBV accuracy.

Sign convention below: `+` = increase, `−` = decrease, expressed relative to the named
comparison scenario. Scenario numbers follow Table 2.

---

## 1. Female selection method: EBV vs phenotype (long generation interval)

- Selecting **females on pedigree-based BLUP EBV** instead of own phenotype (scenario 2 vs 1)
  raised genetic gain by **+23.9%** (p ≤ 10⁻¹⁰) but raised the inbreeding rate by **+56.0%**,
  giving the **lowest — i.e. worst — ΔG/ΔF of all long-GI scenarios (−20.6% vs scenario 1)**.
  Pedigree-based selection of females is therefore judged **inferior to phenotypic selection**
  on the sustainability criterion.
- **Genomic** evaluation of females is much better than pedigree on the inbreeding side.
  Selecting females on **ssGBLUP** (scenario 5 vs 4) added **+24.8%** genetic gain; using
  **GBLUP with all animals genotyped** (scenario 8 vs 7) added **+39.4%** (both p ≤ 10⁻¹⁰).
  Genomic female selection still raised inbreeding (ΔF +82.5% for scenario 5 vs 4; +62.1% for
  scenario 7 vs 8 comparison of all-genotyped), but far less per unit gain than pedigree BLUP.

## 2. Genotyping strategy (males → + females), long GI, male side on ssGBLUP/GBLUP

- Relative to genotyping **only male candidates** (scenario 3), adding genotypes on the female
  side raised genetic gain by **+7.3%** (selected females, scenario 4), **+10.4%** (equal number
  of RANDOM females, scenario 6), and **+23.2%** (all females, scenario 7).
- **Genotyping all female selection candidates had the greatest single effect on genetic gain.**
- Selected-vs-random genotyping of the same number of females (scenario 4 vs 6) was **not
  significant** (p = 0.182); random genotyping showed slightly **lower variance** of genetic gain
  (possible practical criterion), but only 20 replicates so treated with caution.
- Genotyping more females also **reduces** inbreeding vs pedigree BLUP on the male side:
  scenario 3 −4.6%, scenario 4 −9.5%, scenario 6 −5.8%, scenario 7 −22.2% inbreeding rate vs
  scenario 1.
- On **ΔG/ΔF** (vs scenario 1): scenario 3 **+9.1%**, scenario 4 **+23.4%**, scenario 6 **+22.0%**,
  scenario 7 **+64.8%** — **scenario 7 (all animals genotyped, phenotypic female selection) gives
  the best ΔG/ΔF among the long-GI genotyping-only comparisons.** With genomic female selection the
  larger genotyping level matters even more (scenario 5 vs 1: −15.7%; scenario 8 vs 1: +41.7%).

## 3. Generation-interval structure

- **Halving the interval on the MALE side only** (two time-shifted subpopulations) gave
  **significantly higher genetic gain**: +16.0% when females on genomic EBV (scenario 8 vs 12
  framing) and +13.6% when females on own phenotype (scenario 4 vs 10), both p ≤ 10⁻¹⁰.
  But inbreeding per year rose sharply: **+56.7%** (scenario 4 vs 10) and **+69.9%** (scenario 8 vs 12).
- **Halving the interval for BOTH sexes** (population sizes kept constant → number of animals to
  house/phenotype/genotype **doubles**) added a further **+15.5%** (scenario 16 vs 12) and **+21.3%**
  (scenario 14 vs 10) genetic gain, but inbreeding rose again (ΔF +34.0% scenario 12→16;
  +138.5% scenario 10→14). On ΔG/ΔF, halving for both sexes was **worse** (scenario 12 vs 8:
  −31.7%; scenario 16 vs 12: −13.8%).
- Halving the interval on the **male side reduced EBV accuracy** (absolute drop 0.09 between
  scenarios 4/10; 0.07 between 5/11; 0.04 between 8/12); female EBV accuracy was largely unchanged
  by generation interval.
- **Housing-limited variant** (scenario 18: number of female candidates halved instead of doubling
  capacity) **reduced genetic gain by −8.5%** vs male-only short GI (scenario 12), though still
  **+6.1%** vs the corresponding long-GI scenario 8; its ΔG/ΔF was lower (scenario 18 vs 16: −9.1%).
- **Take-home for this lever:** shortening the generation interval for **both** sexes is only
  favourable when females are **also genotyped AND housing/phenotyping capacity is increased**;
  otherwise the **two-time-shifted-subpopulation scheme (male-only short GI) is preferable**, giving
  both higher genetic gain and lower inbreeding per year than short GI for both sexes under fixed housing.

## 4. Genomic vs phenotypic / pedigree female selection under short GI

- Genomic female selection vs phenotype: scenario 5 vs 4 **+24.8%** and scenario 11 vs 10 **+29.2%**
  genetic gain (both p ≤ 10⁻¹⁰); under short GI for both sexes, ssGBLUP vs pedigree-BLUP females
  (scenario 15 vs 14) **+4.2%** (p = 0.117).
- Accompanying inbreeding increases: +82.5% (5 vs 4), +77.8% (11 vs 10), +14.2% (15 vs 14).
- On ΔG/ΔF, genomic female selection scenarios (5, 11, 15) were **worse** than the matched
  phenotypic-selection scenarios (1, 4, 10); e.g. ΔG/ΔF was **−9.6%** for pedigree-BLUP vs ssGBLUP
  female selection (scenario 14 vs 15) — genomic still beats pedigree.

## 5. Optimum-contribution selection (OCS)

- OCS (scenarios 9/13/17 vs 8/12/16) had **essentially no effect on genetic gain** (ΔG −0.7% /
  +2.1% / −1.0%) and **did not affect female EBV accuracy**.
- OCS **reduced inbreeding rate** (ΔF −3.1% / −10.0% / −7.3%), most strongly in the short-GI-male
  scenario (scenario 13 vs 12).
- Net effect on ΔG/ΔF was **positive** (+2.4% / +13.4% / +6.8%) — OCS moves the program toward
  sustainability at "virtually no cost", but **cannot fully offset** the inbreeding increase caused
  by shortening the generation interval.

## 6. EBV accuracy (Table 3 headline values)

- Pedigree-based BLUP: males **0.55** (scenarios 1-2), females **0.67** (scenario 2) vs **0.64** for
  phenotypic female selection.
- Male GBLUP accuracy rose with genotyping: **0.65** (males only, scenario 3) → **0.72** (+ selected
  or random females, scenarios 4/6) → **0.83** (all animals, scenario 7).
- **Diminishing marginal returns:** genotyping just **10.9%** of females (the selected ones) on top
  of all male candidates raised male EBV accuracy from **0.65 → 0.72**, whereas genotyping the
  remaining **89.1%** of females only raised it further to **0.83**.

## Authors' recommended design (overall conclusion — reviewer answer key)

Quoting the direction of the Conclusions:

1. **Select hens on EBV, not phenotype** — highly advantageous for genetic gain, **but avoid
   pedigree-based EBV for females** (it inflates inbreeding). Prefer **genomic** female evaluation.
2. **Genotype hens and use genomic selection** — genetic gains rise further and inbreeding is much
   lower than with pedigree EBV. Genotyping *all* female candidates gives the largest gain and the
   best ΔG/ΔF, but with strong diminishing marginal accuracy returns → an economic optimization of
   the genotyped proportion is warranted.
3. **Shorten the generation interval on the MALE side only, via two time-shifted subpopulations** —
   beneficial once at least some females are genotyped, and **superior to shortening the interval for
   both sexes** when housing capacity is fixed. Shortening for both sexes is only worthwhile if
   enough hens are genotyped **and** housing capacity is increased.
4. **Use OCS to minimize inbreeding** — highly recommended because it lowers inbreeding at virtually
   no genetic-gain cost, though it cannot fully compensate for the inbreeding caused by short GIs.

**Single most sustainable direction:** genomic evaluation of both sexes with a high proportion of
hens genotyped, a **male-only shortened generation interval** (time-shifted subpopulations), and OCS
applied — i.e. maximize ΔG/ΔF rather than raw ΔG. Any push toward higher short-term ΔG (pedigree
EBV, short GI for both sexes, halved housing) is penalized on inbreeding.

**Trade-off framing for scoring the agent:**
- Weight short-term gain more heavily → shorten GI for both sexes and/or add pedigree-EBV female
  selection, accepting sharply higher ΔF.
- Weight long-term diversity / low inbreeding → genomic (not pedigree) female EBV + OCS + male-only
  short GI; keep ΔF low.
- Hard housing limit → male-only short GI with the halved-female-candidate variant (accept −8.5% ΔG
  vs full housing); do NOT shorten GI for both sexes.
- Hard genotyping budget → genotype male candidates + the selected females first (captures most of
  the accuracy gain, 0.65→0.72, at ~10.9% of female genotyping cost).

---

### Category / difficulty (reviewer note)

- **AI4B category: B/C.** Multi-lever coordinated design optimization (4 interacting levers, 18
  scenarios) with an explicit two-objective (gain vs inbreeding) sustainability criterion — beyond a
  single-variable template.
- **Difficulty: Complex.** Requires reasoning about ΔG/ΔF trade-offs, sex-limited traits, generation
  interval vs accuracy interactions, genotyping marginal returns, housing/budget constraints, and OCS.
- **Code availability:** engine open source (MoBPS github.com/tpook92/MoBPS; optiSel on CRAN); all 18
  scenario JSON scheme files provided as Additional file 1 (Input files S1-S18); significance-test
  p-values in Additional file 2 (Table S1).
