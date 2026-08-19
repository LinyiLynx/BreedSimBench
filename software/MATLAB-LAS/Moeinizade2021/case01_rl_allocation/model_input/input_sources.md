# Input source mapping -- MATLAB-LAS_Moeinizade2021_rl_allocation (model_input)

All model_input content is drawn from the METHODS/problem-definition portions of the source
paper only. Results, GEBV outcome values, and any statement of which allocation strategy is best
are excluded from this package (they live in the reviewer-only literature_reference/ package).

Source paper:
- Moeinizade S, Hu G, Wang L. "A reinforcement learning approach to resource allocation in
  genomic selection." Intelligent Systems with Applications 14:200076 (2022).
  DOI: 10.1016/j.iswa.2022.200076.
- Archived from the Creative-Commons arXiv preprint arXiv:2107.10901 (v. 26 Jul 2021), because
  the Elsevier version is behind a bot wall. The arXiv preprint is the openly licensed record of
  the same work and is the basis for source/paper.pdf.

Mapping of model_input fields to source locations (methods/problem-definition only):
- Engine (custom MATLAB R2021-a, LAS-based) ........... Methods; Simulation Results (MATLAB R2021-a,
  p12); LAS framework from Moeinizade et al. 2019 (Intro p2).
- Decision problem: budget B0=1000 over T=5; b_t =
  progeny; sum(b_t)=1000 ............................... Methods "genomic selection resource
  allocation problem" (p4); Simulation Settings (p10).
- Action set A={50,...,350}; <=10 crosses/gen .......... Simulation Settings (p10).
- Dynamic allocation after observing genotypes ......... Methods, MDP formulation (pp4-5).
- MDP state s_t=(g_max, C_t, B_{t-1}); action=b_t;
  objective = max terminal GEBV; budget constraint .... Methods, MDP formulation (pp4-6);
  state/action definitions (p5).
- Integer linear program for C_t (resource-time
  trade-off); potential matrix ........................ Methods (eqs 2-8, referenced p10);
  Figure 3 caption (C matrix, p11).
- Solution: value-based RL + random-forest value
  approximation; backward greedy policy ............... Methods (p3, p6); Simulation Results (p12).
- Genome/marker data: 369 maize inbreds; 1.4M SNPs ->
  10,000 haplotype-block markers; 10 chromosomes;
  initial pop 200 of 369; k=5, m=5 ................... Simulation Settings (p10).
- Metrics: max GEBV final generation (CDF); top-50
  avg GEBV ............................................ Simulation Results (p12); Fig. 4 caption (p13).
- Replication: 300 independent simulations/strategy ... Simulation Results (p12).
- Even-allocation baseline definition ................. Simulation Results (p12).

Input image:
- image_01.png = Figure 2 of the paper, "The simulation flowchart" (initial population ->
  calculate state -> choose action b_t in A -> look-ahead selection -> reproduction -> t>=T? loop
  -> final population). This is a methodological flow diagram; it contains only loop/iteration
  variables (t=1, t>=T, t->t+1) and NO results or GEBV values. Source: clipped from source/paper.pdf
  page 11 (above the Figure 2 caption), rendered at 400 dpi, autocropped, saved at 300 DPI.
  Verified leak-free by media check.

Notes:
- Figure 1 (RL system representation) is also a leak-free schematic but was not needed as a second
  input image. Figure 3 (a sample C-matrix heatmap) was intentionally NOT used as an input image:
  although it is illustrative rather than an optimal-vs-even result, it displays GEBV magnitudes,
  so it is kept out of the model_input package to stay strictly leak-free.
- No public code repository is associated with this paper (see case_overview.md, Code availability).
