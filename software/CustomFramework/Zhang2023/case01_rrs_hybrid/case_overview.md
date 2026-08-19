# Case overview — CustomFramework_Zhang2023_rrs_hybrid

**Case name:** Decision-making strategy for reciprocal-recurrent-selection hybrid maize breeding — predictor × mating × combining-ability under transparent vs opaque simulators (Zhang & Wang 2023)

**Simulation software:** Custom, unnamed modular stochastic RRS hybrid-breeding simulation framework built and coded by the authors (Zhang & Wang, 2023). Interchangeable *simulation* modules (heterotic separation, meiosis/recombination, genotyping, phenotyping) and *decision-making* modules (genomic prediction, genomic selection with mating strategy and a combining-ability criterion); implements the transparent/opaque simulator distinction and models dominance effects explicitly for heterosis. **Not simuPOP** — the paper does not use or mention simuPOP; filed under the `CustomFramework` engine bucket. No third-party engine and no released tool name/repository.

**Species:** Maize (*Zea mays*), hybrid breeding between two heterotic pools. Founder genotypes from a real panel of 369 maize inbred lines with a large genome-wide SNP set and a NAM-based recombination map treated as ground truth.

**Breeding program type:** Reciprocal recurrent selection (RRS) hybrid-breeding program — two heterotic pools (A, B) improved in parallel and mutually crossed each cycle to produce hybrid progeny (population C), run for multiple recurrent cycles (source used T = 6).

**Decision variable:** Decision-making strategy for RRS hybrid breeding, jointly defined by three factors — (1) predictor for breeding-value estimation {perfect, phenotypic, Bayesian (BayesA/BGLR)}; (2) mating strategy pairing selected parents across pools {adjacent, complementary}; (3) genomic-selection / combining-ability criterion scoring the A×B cross GEBV matrix {GCA = means, SCA = maxima} — characterised across two simulator-realism regimes {transparent, opaque} and three heritability levels.

**Candidate levels:** Core factorial = 2 simulators (transparent, opaque) × 3 predictors (perfect, phenotypic, Bayesian) × 2 mating strategies (adjacent, complementary) × 2 combining-ability criteria (GCA, SCA) = 24 experiments. Heritability sensitivity adds H² ∈ {0.2, 0.5, 0.8} on the phenotypic/Bayesian settings (perfect predictor is insensitive to H²).

**Primary metric:** Genetic gain of the hybrid progeny C = average ground-truth GEBV of the top-100 hybrid offspring (population C) per RRS cycle minus the cycle-0 baseline, tracked over T = 6 cycles, averaged across 100 replicates.

**Secondary metrics:** Trajectory of average GEBV of the two parental pools A and B and of hybrid progeny C over cycles; the difference in genetic gain between the transparent and opaque simulators (extent to which transparent simulation overestimates gain); sensitivity of genetic gain to broad-sense heritability H² (phenotypic/Bayesian predictors).

**Input images:** 3 design/setup schematics in `model_input/input_images/` — Figure 1 (RRS workflow), Figure 2 (assumed ground-truth additive-effect architecture per locus for the transparent ~1,000-locus vs opaque ~10,000-locus simulators), and Figure 3 (assumed ground-truth dominant-effect architecture). Figures 2 and 3 are simulation-input effect specifications (analogous to a QTL/effect-size spec), not strategy-comparison results; media-QC confirmed they depict input architecture, not outcomes. Result Figures 4–8 (GEBV/genetic-gain trajectories and sensitivity plots) are excluded from the model input.

**Input completeness:** High. Engine concept, founder panel (369 lines, large SNP set, NAM map), assumed additive+dominance effect architectures, transparent/opaque marker counts (Table 1: transparent 1,000 for both phenotyping and decision; opaque 10,000 phenotyping / 1,000 decision), full RRS step structure (200 individuals → pools A/B → cycle → mutual cross → top-100 C → repeat, T = 6), the three decision factors and their definitions, 24-experiment layout, 100 replicates, and H² sensitivity levels are all specified and reproduced in `model_input/`.

**Literature result completeness:** Moderate/low as numbers, complete as reported. Results are given as **GEBV / genetic-gain trajectories in figures (Figs 4–8)** plus qualitative rankings and interaction statements in the text; there is **no numeric results table** of gains (Table 1 reports only the marker-count design setting). `candidate_results.csv` therefore carries qualitative-finding pointers (value_status = NOT_AVAILABLE) to the exact figures/sections, plus one REPORTED_EXACT row for the Table-1 marker-count design setting (labelled "DESIGN not result").

**Code availability:** None released. The framework was coded by the authors specifically for this study; no public repository, tool name, or configuration files are provided. The Bayesian predictor uses the BayesA model via the R package BGLR.

**Closest current AI4B template:** A multi-factor factorial GS-strategy decision. Related to the AlphaSimR/MoBPS genomic-selection comparison cases, but distinctive in (i) an RRS hybrid (two-pool, heterosis/dominance) framing, (ii) an explicit simulator-realism axis (transparent vs opaque), and (iii) qualitative/figure-based rather than tabulated results. No existing template combines all three; it extends the GS-strategy family with a hybrid-breeding and simulator-fidelity dimension.

**AI4B category (A/B/C):** B/C, leaning C — a multi-factor factorial decision with several interacting axes and a methodological caution (transparent-vs-opaque overestimation) rather than a single dominant, cleanly-tabulated recommendation. The "best" choice is conditional and depends on the assumed simulator realism.

**Difficulty:** Hard. The engine is bespoke, results are qualitative/figure-based (no gain table), and the recommendation is conditional: predictor ranking is clear (perfect > Bayesian > phenotypic) but the GCA-vs-SCA benefit interacts with both the predictor and the simulator regime, and the headline caution is methodological (a transparent simulator overestimates achievable gain). The case tests whether the agent recognises the transparent-simulator overestimation pitfall and the value of SCA + Bayesian prediction under realistic (opaque) conditions.

**Main value for AI4B:** Tests whether the agent (i) treats the choice of simulator realism as a first-class modelling decision and flags that a transparent simulator (markers = phenotype-generating loci) is likely to overestimate real breeding gains; (ii) recommends genomic (Bayesian) over phenotypic prediction while recognising the perfect predictor as an unattainable upper bound; and (iii) recognises that combining-ability criterion (SCA vs GCA) and mating strategy interact with the predictor and regime — SCA lifting the Bayesian predictor toward the perfect bound specifically under the realistic opaque simulator. It probes conditional, interaction-aware reasoning and methodological skepticism rather than single-number optimisation.

## Missing information
- **No numeric genetic-gain table.** All gain/GEBV magnitudes exist only as figure trajectories (Figs 4–8); `candidate_results.csv` uses NOT_AVAILABLE pointers to the exact figures/sections. Per-cell means/SD/SE and cross-experiment effect sizes are not tabulated in the source.
- **Exact assumed effect values** (per-locus additive and dominance effects, Figs 2–3) are shown as architecture plots, not listed as numbers.
- **Founder SNP count** is reported in the source as "L = 140,6757" (as printed); the intended value is ambiguous in the text and is transcribed verbatim in `context.txt` rather than silently corrected.
- **Replicate variability** (variance/CI across the 100 replicates) is not reported per experiment; only the mean trajectories are shown. `sd`/`se`/`ci`/`seed_count` left blank in `candidate_results.csv`.
- **Heritability sensitivity** is shown only for the phenotypic and Bayesian predictors (Figs 7–8, experiments 5–12 and 17–24); exact per-H² gains are not tabulated.
- No random **seed** values reported (100 replicates/setting).
