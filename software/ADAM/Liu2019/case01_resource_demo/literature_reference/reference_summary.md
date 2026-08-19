# Reference summary (reviewer-only) — ADAM_Liu2019_resource_demo

> Liu H, Tessema BB, Jensen J, Cericola F, Andersen JR, Sørensen AC. *ADAM-Plant: A Software for
> Stochastic Simulations of Plant Breeding From Molecular to Phenotypic Level and From Simple
> Selection to Complex Speed Breeding Programs.* Front. Plant Sci. 2019;9:1926.
> doi:10.3389/fpls.2018.01926. PMC6333911. Open access (CC BY 4.0).

**This file contains the answer and is for reviewers only. Do NOT expose to the model.**

## 1. What was compared
Three breeding plans for a commercial self-pollinated wheat program (cross ~20 parents, F1→F8,
parallel annual cycles, 25-year horizon), differing only in how genomic information and generation
speed are used:
- **Plan A — PS** (phenotypic selection): all selection on phenotypic/plot records, one
  generation/year.
- **Plan B — GS** (genomic selection): 10-year phenotypic burn-in identical to A, then GEBV-based
  selection from stage F5 in years 11–25.
- **Plan C — SPB** (speed breeding + GS): identical to B, but generations F1–F4 are advanced within
  a single year (rapid generation cycling).

Secondary factor: genetic correlation between preliminary-yield-trial yield (YP) and
advanced-yield-trial yield (YA), at four levels {0.1, 0.3, 0.5, 0.7}. BVP–yield genetic correlation
fixed at 0 in every scenario. 3 plans × 4 correlations = 12 scenarios; 60 replicates per plan.

## 2. Primary metric
Rate of genetic gain for YA (the breeding goal) over generations 11–25, in standardized
genetic-variance units. Secondary: additive genetic variance for YA remaining at generation 25.

## 3. Headline result (the answer)
**Ranking of the rate of genetic gain: SPB > GS > PS.**
- GS approximately **doubles** the rate of genetic gain relative to PS (abstract; discussion:
  "even adding 2000 genotypes per breeding cycle could result in 2 times higher genetic gain").
- Speed breeding (**SPB**) gives the highest rate of genetic gain of the three: the SPB rate
  (0.28–0.46 across correlation levels) was **2–2.5× higher than PS** and **7–20% higher than GS**
  (source Results text; Table 1).
- Numeric rate of genetic gain (Table 1): PS 0.08–0.15, GS 0.26–0.38, SPB 0.28–0.46 (increasing
  with the YP–YA correlation).

## 4. Genetic-variance trade-off
- End-of-program (generation-25) additive genetic variance for YA was **highest under PS and lowest
  under GS** (Table 1: PS ≈ 1.45–1.48; GS ≈ 0.53–0.55; SPB ≈ 0.57–0.65).
- PS retains the most variance because less accurate selection fixes fewer favorable alleles.
- Among the two GS plans, **SPB maintained more genetic variance than GS** while also giving higher
  gain, because the parent lines were updated more rapidly (discussion).
- Genetic variance was **not** influenced by the YP–YA genetic correlation.

## 5. Effect of the YP–YA correlation
Higher YP–YA correlation increased the rate of genetic gain for all plans (e.g. SPB 0.28→0.46 as
correlation goes 0.1→0.7), but did not change the ranking (SPB > GS > PS at every level) and did
not affect the end-of-program genetic variance.

## 6. Resource / time cost (the "resource allocation" framing)
Running time per replicate on a Linux server: **PS and GS ≈ 2 h 15 – 2 h 30 min each; SPB ≈ 6 h 40
min** (60 replicates per plan). Speed breeding buys the highest gain but at markedly higher
compute/time (and, in practice, generation-advancement infrastructure) cost — the paper frames the
choice as selecting the best-fit strategy given available resources.

## 7. Relation to the companion case
This is the ADAM-Plant **software paper**; its worked example is the basis of this case. It is
distinct from `ADAM_Tessema2020_wheat_gs`: Tessema2020 compares **two** strategies (PS vs GS) across
**five** correlations with BVP–yield corr = 0.1, over a 25-year overlapping program, and finds GS
roughly triples gain. Liu2019 adds the **third (speed-breeding)** strategy, uses BVP–yield corr = 0,
and frames the decision as resource allocation.

---
### Category / difficulty (reviewer note)
AI4B category **B** (moderate build-out from an existing template; three candidate plans with a
speed-breeding/resource dimension). Difficulty **Moderate**: the engine, program structure, traits,
and metric are fully specified, but the model must reproduce a 25-year parallel-cycle program with a
burn-in, GEBV prediction, and generation compression, and must weigh a genetic-gain-vs-variance and
gain-vs-resource trade-off rather than optimize a single number.
