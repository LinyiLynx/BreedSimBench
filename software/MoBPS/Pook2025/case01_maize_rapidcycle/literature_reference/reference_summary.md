# Literature Reference Summary — Pook, Tost & Simianer (2025), MoBPS maize rapid-cycle pre-breeding

**Reviewer-only (Part B).** This file contains the paper's actual findings, recommended strategy,
and trade-offs. It must NOT be placed in `model_input/`.

**Source:** Pook T., Tost M.L., Simianer H. (2025) *Optimization of recurrent rapid cycle breeding
in maize for sustained long-term genetic improvement via stochastic simulations.* G3:
Genes|Genomes|Genetics 15(7):jkaf100. DOI 10.1093/g3journal/jkaf100. PMC12239619. CC BY 4.0 (open
access). Engine: MoBPS v1.9.06 + AlphaMate v0.2.0.

All genetic-gain figures are in genetic standard deviations (gSD) after 30 breeding cycles unless
stated otherwise; percentages are relative to the respective basic scenario; every scenario is the
mean of 250 stochastic simulations. Exact numbers and their source locations are in
`candidate_results.csv` and `result_sources.md`.

---

## 1. The core problem the paper studies
A maize rapid-cycle recurrent-selection (pre-breeding) program can run many genomic-selection cycles
quickly, but the authors show that **naive fast cycling collapses after only a few cycles**: without
maintaining the training data and the diversity, genetic gain plateaus, prediction accuracy falls,
and the base population becomes almost fully fixed. The study systematically sweeps four design
levers to find a coordinated strategy that keeps gain rising across a long 30-cycle horizon.

## 2. Baseline behavior (no additional phenotyping) — the failure mode
- Most of the total genetic gain is realized in the **first ~2 cycles**, after which the curve
  plateaus; the per-cycle gain decays toward zero by cycle 30.
- Final baseline gains: **cross trait ≈ 3.40 gSD, DH trait ≈ 4.28 gSD**.
- Two causes of the plateau: (i) **severe loss of genetic diversity** — the genetic standard
  deviation after 30 cycles is reduced by ~**74%**; (ii) **prediction accuracy collapses** — the
  correlation between true genomic values and estimated breeding values falls from ~**0.72** (cycle
  1) to ~**0.18** (cycle 30) as the selected material drifts away from the phenotyped training set.
- Population becomes almost fully homozygous: share of heterozygous variants drops from **10.9% to
  1.6%**, and **94.3%** of markers are fixed after 30 cycles.

## 3. Training-data update (lever 1) — the single most important fix
- **Phenotyping the crosses** (F2 test-cross performance, ~2-cycle lag) stabilizes prediction
  accuracy at ~**0.55** across all cycles and roughly **doubles** the long-term cross-trait gain
  (to ≈ **6.80 gSD, +100%** vs baseline). It gives only a small DH-trait improvement (≈ **4.54 gSD,
  +6%**), because it informs cross performance more than per-se performance.
- **Phenotyping DH lines** (per-se performance, ~4-cycle lag, only ~200 of ~1,035 lines) is the lever
  that lifts the **DH-trait** long-term gain to ≈ **6.95 gSD** (the abstract's DH headline), securing
  sustained progress on the inbred-line trait that cross-phenotyping alone does not.
- Takeaway: **keeping the training set current is necessary** to avoid the plateau; which material to
  phenotype should match which trait (cross vs DH) the breeder most wants to advance.

## 4. External germplasm (lever 2) — replenishing diversity
- Introducing external material each cycle causes a **small short-term penalty** (the outside
  material is genetically slightly inferior; first few cycles ≈ 3.37/4.10 gSD, about −1%/−4%), but
  the scenarios are **on par by ~cycle 15–20 and substantially higher thereafter**.
- Combined with phenotyping crosses, external material raises the **cross-trait** gain to ≈ **9.34
  gSD (+174%** vs the no-new-material cross scenario) and the DH trait to ≈ **5.48 gSD (+28%)**.
- Combined with phenotyping DH lines, it raises the **DH-trait** gain to ≈ **7.78 gSD (+82%)** and
  the cross trait to ≈ **6.65 gSD (+95%)**. (The abstract pairs the two strategies' best trait gains
  with external material as **9.34 / 7.89 gSD** for cross / DH.)
- Diversity benefit is large: with external material all scenarios retain ~**60%** of initial
  diversity, ~**12%** heterozygous variants and ~**35%** fixed markers — versus the baseline's 1.6% /
  94.3%. This is the main long-term diversity safeguard.

## 5. Mating allocation via AlphaMate (lever 3) — optimum-contribution selection
- The AlphaMate "angle" (TargetDegrees; low = push gain, high = protect diversity) is swept over
  {10…70}. The **optimal angle depends on the base scenario**:
  - Baseline: best around **angle 40 → 3.70 gSD (+9%)**; here low angles improve *both* gain and
    diversity, because reducing early over-exploitation helps the long run.
  - Phenotype-crosses base: best around **angle 50 → 8.71 gSD (+29%)** — the largest relative
    AlphaMate benefit.
  - External-material base: best around **angle 40 → 9.77 gSD (+4%)** — only a small extra benefit,
    because external material already supplies diversity, leaving little for OCS to add.
- Takeaway: OCS mating helps most when diversity is *not* otherwise being replenished; its marginal
  value shrinks once external germplasm is used.

## 6. Selection intensity (lever 4) — founder DH lines and F2 lines/cycle
- **F2 lines selected per cycle** (baseline 30; swept 10–200): **high intensity (10–20 selected)**
  gives a short-term boost but is **worse long-term** — final gains 2.86 / 5.04 / 9.09 gSD for the
  three base scenarios (−15% / −26% / −3%); the basic scenario overtakes the 10/20-line scenarios
  after ~5–7 cycles. **Lower intensity (more F2 selected)** sacrifices short-term gain but protects
  long-term diversity and **overtakes the baseline after ~10–15 cycles** (≈ 3.63 gSD, +7%) when no
  external material is used.
- **Founder DH lines used** (baseline 10; swept 5–50): using only **5** founders gives a tiny cycle-1
  edge but is worse long-term for the two no-external scenarios (3.15 / 6.29 gSD, −7% / −7%); using
  **50** founders helps the long run (3.59 / 6.98 gSD, +6% / +3%) **only when no external material is
  added**. With external material, founder counts of 10/20/30/50 give very similar gains, because the
  external inflow dominates the diversity budget.

## 7. Recommended coordinated strategy (author conclusion)
For **sustained long-term gain with maintained diversity**, the paper's coordinated recommendation is
to **combine (a) continuous training-data updating by phenotyping** — crosses if the cross trait is
the target, DH lines if the per-se trait is the target — **(b) regular introduction of external
germplasm** to replenish diversity despite a modest short-term penalty, **(c) optimum-contribution
mating via AlphaMate at a moderate angle** (~40–50; most valuable when external material is *not*
used), and **(d) avoiding overly high selection intensity** (do not select too few F2 lines; do not
over-restrict founder DH lines). The dominant levers are training-data updating and external material;
AlphaMate angle and selection intensity are second-order tuning knobs.
- **If short-term gain is weighted more heavily:** use higher selection intensity (fewer F2 lines
  selected) and skip/limit external material early — this maximizes the first few cycles but caps the
  long-run ceiling.
- **If long-term diversity is weighted more heavily:** increase external-material share, use lower
  selection intensity (more F2 lines selected) and/or more founder DH lines, and a higher AlphaMate
  angle — accepting lower short-term gain for a higher sustained ceiling and preserved diversity.

## 8. Reproducibility / compute (reviewer note)
Single-core runs on a 2× Intel Xeon Platinum 9242 (3.80 GHz), ~2.5–3.3 GB RAM. Per baseline
simulation ≈ 250 s (≈174 s generation + ≈72 s breeding-value estimation); +phenotyping ≈192 s for BV
estimation; +external material adds ~12 min; AlphaMate scenarios ≈2.0 h (≈4 min/run). Code: MoBPS
(github.com/tpook92/MoBPS), AlphaMate (github.com/AlphaGenes/alphamate); founder genotypes from Mayer
et al. 2020 (figshare). Exact MoBPSweb project supplied in the paper's Supplementary material.

---

### Category / difficulty (reviewer note)
**AI4B category B/C** — a multi-factor, *coordinated* breeding-program design problem: the answer is
not a single scalar but a joint choice across four interacting levers, with explicit short-term vs
long-term and gain-vs-diversity trade-offs. **Difficulty: Complex** (long 30-cycle horizon, multiple
correlated traits and DH/cross variants, interacting levers whose optimal settings depend on each
other, and a stochastic engine requiring 250 replicates per scenario). Its main value for AI4B is as
a test of *coordinated multi-lever reasoning under trade-offs*, not single-parameter optimization.
