# Literature Reference Summary — Hassanpour et al. 2025 (EA optimization of wheat breeding programs)

**REVIEWER-ONLY.** Contains full results, author recommendations, and trade-offs.
Do NOT place any of this content in the `model_input/` package.

**Source:** Hassanpour A., Rohde A., Simianer H., Pook T. (2025). *Optimizing breeding
program design through stochastic simulation and evolutionary algorithms in wheat.*
bioRxiv preprint, posted 7 May 2025. DOI: 10.1101/2025.05.01.651521.
**Licensing:** bioRxiv preprint, all-rights-reserved (NOT CC-licensed). Handled as a
NON-OA exception per user decision — full case built, PDF held reviewer-only, cite via DOI.

---

1. **Problem framing.** The study introduces a *simulator-agnostic* framework that couples
   a stochastic breeding-program simulation with an **evolutionary algorithm (EA)** to jointly
   optimize many program-design parameters at once, under a fixed annual budget. It is applied
   to TWO independent wheat programs: (i) a **wheat LINE program** simulated in **AlphaSimR
   v1.5.3**, and (ii) a **wheat HYBRID program** simulated in **MoBPS v1.11.64**. The EA searches
   the design space (crosses, DH numbers, trial sizes, parent-recycling shares, and — for hybrids —
   a binary testcross-stage decision) to maximize a genetic-gain-based objective while respecting
   budget and practical constraints.

2. **Line program — baseline and design space (AlphaSimR).** Baseline = the GS-constrained
   scheme of Bančič et al. (2024). Fixed budget **504,000 $/cycle**, with the constraint
   `n_Cross·n_DH·45 + n_PYT·100 + n_AYT·750 + n_EYT·1000 ≤ 504,000`. **Six** design parameters were
   optimized: n_Cross, n_DH, n_PYT, n_AYT, n_EYT, n_ParentsReplace. Horizon 20 years, 100
   replicate simulations, EA run to iteration 150. Two objectives were studied separately:
   **gain-only** and **gain+diversity** (composite objective with **80% weight on genetic gain**,
   20% on diversity).

3. **Line program — RESULT (gain-only objective).** The EA gain design achieves
   **+32.6% genetic gain** over the baseline at year 20 (Fig. 6A). This comes at the cost of a
   **73% reduction in genetic variance** (relative to year 1) versus a **43% reduction** in the
   baseline (Fig. 6B) — i.e. faster diversity depletion is the price of the higher gain.

4. **Line program — optimized design (gain-only, Table 6).** Relative to the baseline
   (n_Cross=100, n_DH=89, n_Cross×n_DH=8900, n_PYT=500, n_AYT=50, n_EYT=10, replace 10=20%),
   the EA gain design uses **many more crosses (401)**, **far fewer DH per cross (14)**, a
   **lower total DH (5614)**, slightly fewer PYT (407), **many more AYT (230)**, more EYT (14),
   and **replaces 92% of parents (46)** each cycle. Interpretation: broaden the crossing base,
   thin each family, push resources into advanced yield trials, and recycle parents aggressively.

5. **Line program — RESULT (gain+diversity objective).** With the composite objective the EA
   design gives a more modest **+4.5% genetic gain** but simultaneously **+9% more remaining
   genetic diversity** than the baseline (Fig. 6). This is the trade-off arm: a smaller gain
   improvement bought back by explicitly valuing diversity.

6. **Line program — optimized design (gain+diversity, Table 6).** n_Cross=275, **n_DH=32 per
   cross** (vs 14 in gain-only), **total DH=8800 (near baseline)**, n_PYT=677, n_AYT=26, n_EYT=5,
   and **parent replacement back at 20% (10)** (vs 92% in gain-only). Interpretation: keeping more
   DH per cross and turning parents over slowly preserves diversity while still improving gain.

7. **Hybrid program — baseline and design space (MoBPS).** Baseline = a two-part-style hybrid
   scheme (population improvement + product development) with doubled haploids. Fixed budget
   **2,363,550 $/cycle**. **17** design parameters were optimized across female and male sides
   (binary rep_TC2_YTf; per-side n_Cross, n_DH, n_OBS1/2/3; parent-recycling shares n_OBS1/2/3_Share).
   Genome: 21 chromosomes, 1.43 M markers, 1000 SNP/chr; 3 traits (grain yield GY, protein content
   PC, resistance/disease RD) with per-se and cross realizations; **GxE across 10 environments**;
   MAS on ~15% of QTL; index weights GY=3, PC=1, RD=1; **discounted-gain objective (discount r=0.05)**.
   Horizon 20 years, 100 replicates, EA run to visual convergence (iteration 75 reported).

8. **Hybrid program — RESULT (gain).** The EA hybrid design delivers **+8.8% additional genetic
   gain on the female side** and **+4.5% on the male side** at year 20 versus the baseline
   (Fig. 10A female, Fig. 10B male). The female-side advantage widens over the horizon; the
   male-side advantage is smaller.

9. **Hybrid program — optimized design (Table 7).** The EA **excludes the second testcross yield
   trial on the female side (rep_TC2_YTf = FALSE**; baseline TRUE) — identified almost immediately
   (fixed from iteration 14 onward; Fig. S4A). Female side: **24 crosses** (vs 100), **11,052 DH**
   (vs 10,000), OBS3f at the **minimum 15** (vs 30), recycling shares shifted from 0.60/0.10/0.10 to
   **0.42/0.21/0.17** (toward OBS2/OBS3). Male side: **87 crosses** (vs 100), **9,469 DH** (vs 10,000),
   OBS3m=21, shares 0.55/0.10/0.15. Interpretation: fewer, better female crosses; drop a redundant
   testcross stage; recycle from later observation stages.

10. **Hybrid program — mechanism (Table 8, selection intensity i and ΔG).** Per-step ΔG is slightly
    higher for the EA scheme at most stages; cumulative ΔG (female) **1.97 (EA) vs 1.94 (baseline)**
    and (male) **1.91 (EA) vs 1.79 (baseline)**. Small per-cycle edges compound into the year-20
    gain differences. Selection intensities differ by step (e.g. OBS1→OBS2 female 55% EA vs 60%
    baseline; male 32.7%).

11. **Diversity in the hybrid program (Fig. 12).** Both schemes reduce heterozygosity over 20 years
    (from **30.5% at year 0**). By year 20 the **baseline retains 29.8%** vs **28.4% for the EA
    scheme** — a stronger diversity decline under the EA, because the hybrid objective targeted gain
    only. The authors note overall levels remain high and gains do not decline over time, and that
    diversity maintenance "could be simply added by modification of the objective function."

12. **EA convergence.** The line-program EA objective stabilizes around iterations 50–90 (Fig. S1A);
    the hybrid-program EA reaches its reported optimum by iteration 75, with the rep_TC2_YTf decision
    fixed from iteration 14 (Figs. S3–S5). These are graphical/qualitative (no single tabulated value).

13. **Author recommendation / conclusion (p39).** The combination of stochastic simulation and an
    EA is presented as a **powerful decision-support tool** — explicitly **not a replacement for
    breeder expertise**. It systematically explores continuous and class design variables, uncovers
    improvements that conventional tuning may miss, and helps breeders **navigate trade-offs**
    (phenotyping vs genotyping; evaluating more candidate lines vs fewer in greater detail). The
    correct "answer" for AI4B is therefore a *reallocated program design* per objective, plus an
    articulation of the gain-vs-diversity trade-off — not a single scalar.

14. **Compute / implementation.** Line simulations (AlphaSimR v1.5.3): ~1 min and ~0.5 GB peak RAM
    per simulation on a single core. Hybrid simulations (MoBPS v1.11.64): ~40 min and ~8 GB peak RAM
    per simulation on 2 cores. Orchestrated with the **Snakemake v7.21.0** workflow manager on a
    **SLURM** cluster (Intel Platinum 9242, 2×48-core 2.3 GHz).

15. **Code availability (public).** Baseline line script: `HighlanderLab/jbancic_alphasimr_plants`.
    EA framework + both wheat scripts: `AHassanpour88/Evolutionary_Snakemake`
    (`script_wheatline/` and `script_wheathybrid/`). The EA framework is **patent pending**
    (EP24164947.4, EP24188636.5; applicants BASF Agricultural Solutions Seed US LLC and
    Georg-August-Universität Göttingen); academic/noncommercial use is possible under a public license.

---

**Category / difficulty (reviewer note).** AI4B category **B**; difficulty **Complex**. This is a
multi-parameter *joint* optimization under a fixed budget, run on **two different simulators**
(AlphaSimR + MoBPS) with **two objectives** for the line program (gain-only vs gain+diversity) and a
discounted, two-sided (female/male), GxE, multi-trait objective for the hybrid program. The
deliverable is a full reallocated program design per objective plus a gain-vs-diversity trade-off
statement, which makes it a strong discriminator of constraint-aware, multi-objective design
reasoning. **Licensing: NON-OA exception** (all-rights-reserved bioRxiv preprint; PDF reviewer-only;
cite via DOI 10.1101/2025.05.01.651521).
