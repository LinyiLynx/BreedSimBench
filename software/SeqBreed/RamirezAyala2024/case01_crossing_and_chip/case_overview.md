# Case overview — SeqBreed_RamirezAyala2024_crossing_and_chip

- **Case name:** Genomic selection in tropical beef crossbreeding — crossing scheme × SNP-chip design (Ramírez Ayala et al. 2024)
- **Simulation software:** SeqBreed (Pérez-Enciso et al., 2020) — Python forward-in-time simulator seeded with REAL high-density bovine SNP haplotypes, with built-in GBLUP genomic prediction (NOT QMSim; case relocated from a QMSim folder after engine correction)
- **Species:** Beef cattle (Bos taurus × Bos indicus); founder base = real WIDDE-database SNP genotypes for Angus (taurine) and a generic Indicus (Brahman+Nelore) population
- **Breeding program type:** Tropical/subtropical beef crossbreeding program introducing genomic selection; comparison of crossing schemes and SNP-panel designs for genomic-prediction accuracy
- **Decision variable:** Two coupled choices — (A) crossing scheme applied to the zebu × taurine cross, and (B) 50k SNP-chip design used for genotyping
- **Candidate levels:** A = {F1/terminal, grading up, rotational}; B = {Chip 1 = 50k random; Chip 2 = 50k with max Angus-vs-Indicus allele-frequency difference 0.09; Chip 3 = Chip 2 + Angus 0.2<MAF<0.8}; full grid = 3 × 3 = 9 combinations, each evaluated for 3 traits
- **Primary metric:** Predictive ability (PA) = correlation between predicted and actual phenotype under GBLUP cross-validation
- **Secondary metrics:** Marginal (global) PA of each SNP chip; marginal PA of each crossing scheme; per-trait PA (shear force, growth, tolerance) per chip × scheme
- **Input images:** None — all four source figures are results/descriptive-analysis figures (Fig 1 = founder PCA; Figs 2-4 = PA comparisons) and are held reviewer-only
- **Input completeness:** High — crossing schemes, chip definitions, trait heritabilities/inheritance, causal-SNP selection, effect distribution, real founder-data provenance and QC, simulation protocol (400 animals/scheme; F1=1 gen; others=4 gens×100 progeny), GBLUP + cross-validation design, and the metric definition are all specified.
- **Literature result completeness:** Medium-High — the six marginal PA values (3 chips + 3 crossing schemes) are reported exactly (Figs 3-4/text) and transcribed to candidate_results.csv; but per-trait/per-combination PA values are shown only as boxplots (Fig 2) with no numeric table (recorded NOT_AVAILABLE). No replicate SE/CI reported.
- **Code availability:** No public code repository. Engine SeqBreed is publicly available (Pérez-Enciso et al., 2020); founder genotypes are from the public WIDDE database; data "available from the corresponding author upon reasonable request."
- **Closest current AI4B template:** Genomic-prediction design/optimisation cases; related to the mating-design accuracy case (QMSim_Ansari2024) but here the decision is joint (crossing scheme × SNP panel) and uses real SNP data with a dominance trait.
- **AI4B category (A/B/C):** C — joint (two-axis) optimisation over discrete decision variables with trait-dependent behaviour; the model must return a pair of choices plus a nuance about SNP-panel restriction and the dominance trait.
- **Difficulty:** Complex — real-SNP founder data, two coupled decisions, three traits with mixed inheritance (additive vs complete dominance), an atypical engine (SeqBreed), and a counter-intuitive result (the panel enriched for between-breed-informative SNP is NOT best; random wins).
- **Main value for AI4B:** Tests whether the agent can (1) jointly optimise a crossing scheme and a genotyping-panel design rather than a single lever, (2) recognise that random SNP selection beats allele-frequency-difference-based selection for within-population genomic prediction (and that over-engineering the panel can hurt), (3) identify rotational crossing as the accuracy-maximising scheme via maintained genetic diversity, and (4) reason about trait-specific behaviour, especially that a dominance-controlled tolerance trait is predicted less accurately and is less sensitive to these design choices. Adds a real-SNP, applied-tropical-beef case and a new engine (SeqBreed) to the library.

## Missing information
- No public code repository; SeqBreed parameter/config files and analysis scripts are described but not archived.
- Per-trait and per-combination PA values are presented only graphically (Fig 2); exact per-cell numbers are not tabulated in the paper.
- No replicate standard errors or confidence intervals are reported for the PA values (SD/SE/CI columns blank in candidate_results.csv).
- Per-breed sample sizes are modest (ANG N=52, IND N=77 after QC), which the authors flag as a limitation on generalisability.
- The number of cross-validation folds/replicates and random seeds are not fully specified.
- Founder genotype data are available only "upon reasonable request," not deposited with the paper.
