# Case overview — ADAM_Liu2019_resource_demo

**Case name:** Phenotypic vs genomic selection vs speed breeding in a commercial wheat program — resource-allocation comparison (ADAM-Plant, Liu et al. 2019)

**Simulation software:** ADAM-Plant (Liu et al., 2019) — stochastic self-/cross-pollinated crop-breeding simulator with overlapping annual cycles, QTL/marker genotypes, genomic (GEBV) prediction, speed breeding, and multi-trait GxE. (This case is built from the software paper's worked example.)

**Species:** Bread wheat (*Triticum aestivum*), self-pollinated inbred-line variety development. Founder genome from a realized commercial wheat data set (988 genomes; Cericola et al. 2017).

**Breeding program type:** Commercial inbred-line program (cross ~20 parents -> seven generations of selfing, F1->F8) run continuously for 25 years with parallel annual cycles; three deployment plans (phenotypic selection, genomic selection, speed breeding + GS) compared as a resource-allocation choice.

**Decision variable:** Breeding plan / deployment of genomic information and generation speed — (A) phenotypic selection, (B) genomic selection (GEBV from F5 after a 10-year phenotypic burn-in), or (C) speed breeding with GS (F1-F4 advanced within one year) — studied across four levels of YP-AYT genetic correlation.

**Candidate levels:** 3 breeding plans (PS, GS, SPB) × 4 YP-YA genetic-correlation levels (0.1, 0.3, 0.5, 0.7) = 12 scenarios. BVP-yield correlation fixed at 0 in every scenario.

**Primary metric:** Rate of genetic gain for the YA (advanced-yield-trial) yield breeding goal over generations 11-25, in standardized genetic-variance units (60 replicates).

**Secondary metrics:** Additive genetic variance for YA remaining at generation 25 (variance available for future selection); resource/time cost per plan (per-replicate running time as a proxy for generation-advancement/infrastructure cost).

**Input images:** 4 design schematics in `model_input/input_images/` — Figure 2 (parallel-cycle program structure), Figure 3 (speed-breeding structure), Figure 4 (one PS cycle), and Figure 6 (one GS cycle). All design-only (no results). Source Figure 1 (generic software architecture) and result Figures 5/7/8 are excluded from the model input.

**Input completeness:** High. Engine, founder genome (9582 loci, 1039 QTL, 8543 markers), three traits with heritabilities, full per-stage breeding structure (225->75->30->5), burn-in/GS/speed-breeding definitions, and evaluation protocol are all specified and reproduced in `model_input/`.

**Literature result completeness:** High for both reported metrics — Table 1 gives the rate of genetic gain and the generation-25 genetic variance for all three plans at all four correlation levels (24 exact values). Per-cell SE/SD are not reported; running-time figures are given in text. The average-breeding-value trajectories exist only as figures (retained reviewer-side).

**Code availability:** The ADAM-Plant engine is described in this paper (Liu et al., 2019); no public repository of the study-specific parameter files is provided.

**Closest current AI4B template:** A multi-strategy GS-deployment case with a resource/speed-breeding dimension — closest to the companion `ADAM_Tessema2020_wheat_gs` (PS vs GS) but extended with a third (speed-breeding) plan and a resource-allocation framing.

**AI4B category (A/B/C):** B — comparison of >2 candidate plans giving a clear ranking with quantified effect sizes, plus a genetic-variance and a resource/time trade-off to characterise.

**Difficulty:** Moderate. The primary ranking (SPB > GS > PS; GS ~doubles PS; SPB adds a further 7-20% over GS) is clear, but the case requires reproducing a 25-year parallel-cycle program with a burn-in, GEBV prediction, and generation compression, and weighing gain against (i) the end-of-program genetic-variance trade-off (PS retains most, GS least) and (ii) the markedly higher compute/time cost of speed breeding.

**Main value for AI4B:** Tests whether the agent frames genomic-information deployment as a resource-allocation decision — recommending speed breeding for the highest rate of gain while explicitly weighing its higher cost and reporting the genetic-variance trade-off — rather than treating "more gain" as unconditionally optimal. Complements Tessema2020 by adding the speed-breeding option and the cost dimension.

## Missing information
- **Per-cell SE/SD** for the rate of genetic gain and the generation-25 variance are not reported (Table 1 gives point values only; `sd`/`se` left blank in candidate_results.csv).
- The **average-YA-breeding-value trajectories** are shown only in Figures 5/7/8 (no numeric time series); retained reviewer-side.
- **Resource cost** is quantified only as per-replicate running time (PS/GS ≈2 h 15-2 h 30; SPB ≈6 h 40); the real-world infrastructure/labour cost of generation advancement is discussed qualitatively, not costed.
- Exact **economic weight** on YA and the full genetic/residual **covariance matrices** are described structurally but not given as numbers.
- **Training/reference-population size** ("~2000 genotypes per cycle") is stated in discussion but its optimum is not tuned.
- No random **seed** values reported (60 replicates; seed_count left blank in candidate_results.csv).
