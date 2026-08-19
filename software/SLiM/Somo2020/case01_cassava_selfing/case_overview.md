# Case overview — SLiM_Somo2020_cassava_selfing

**Case name:** Incorporating a selfing generation to purge deleterious alleles in a cassava genomic-selection program — NoSelf vs Self vs Self+ (Somo & Jannink 2020)

**Simulation software:** SLiM (forward-in-time natural-selection population simulator) used to generate the founder population carrying realistic recessive deleterious mutations (parameterised by fitness coefficients s and h), coupled with the **BreedingSchemeLanguage (BSL)** R package (Yabe et al., 2017) to simulate the breeding program (mutations re-parameterised as quantitative-trait effects proportional to s, with the same dominance; no new mutation during breeding). Filed under the `SLiM` engine bucket.

**Species:** Cassava (*Manihot esculenta*), a clonally propagated, self-compatible crop with high recessive genetic load and known inbreeding depression. The simulated genome is a simplified stand-in; the real cassava genome (~770 Mbp, 18 chromosomes, ~2,412 cM) is described for context.

**Breeding program type:** Recurrent genomic-selection program (ridge-regression GEBVs) with an optional inserted self-fertilization (S1) generation for purging recessive deleterious alleles; five recurrent GS cycles.

**Decision variable:** Whether, and in what form, to incorporate a generation of selfing (with phenotypic "purging" selection on selfed S1 progeny) into the GS program — choose among NoSelf (no selfing), Self (insert a selfing/purging generation), and Self+ (Self, plus feeding S1 family means back into the genomic-prediction training population).

**Candidate levels:** 3 breeding schemes {NoSelf, Self, Self+}, examined primarily across 3 founder/training-population sizes {200, 600, 1500} (= 9-cell core reported in Table 2 and Figs 1/4/5), with additional sensitivity contrasts around the standard scheme: marker density {1,200 vs 3,600 per chromosome}, selection intensity {10%/6% vs 5%/3%}, and gene-action model {directional dominance vs additive}.

**Primary metric:** Change in mean genotypic (genetic) value across the five GS cycles for each scheme (gain from selection), relative to the founder baseline, averaged over 24 replicates.

**Secondary metrics:** Weighted composite favorable-allele frequency (weights 4/8/16/30 for QTL effect classes S/M/L/XL) and per-class favorable-allele frequency across cycles; homozygous-deleterious genotype frequency; inbreeding depression (loss of genetic value from one generation of selfing, founder vs Cycle 5) per scheme; and the behaviour of genomic-prediction accuracy across cycles (including training/candidate relatedness changes).

**Input images:** None. The source contains no design/workflow schematic figure — all seven figures (Figs 1–7) are results and Table 2 is a result. `model_input/input_images/` is intentionally empty; the breeding-scheme and genome/QTL design (including the Table 1 mutation/QTL effect-class parameters) are specified textually in `model_input/context.txt`. All result figures are retained reviewer-side.

**Input completeness:** High. Two-simulator setup (SLiM founder + BSL breeding), founder-genome model (mutation rate 1e-7/bp/gen, 12,000 generations, census 500), QTL effect classes and dominance, trait/heritability, full per-scheme breeding structure (60 parents, 10 S1/parent, 5/family kept, 1,000 outbred, best 60), the four secondary axes, 5 cycles, and 24 replicates are all specified and reproduced in `model_input/`.

**Literature result completeness:** Moderate. One numeric results table — **Table 2** (inbreeding depression, 3 schemes × 3 founder sizes = 9 values, SE 0.08, 24 reps) — is transcribed exactly. All other results (gain trajectories, allele-frequency and deleterious-homozygote trends, the additive-vs-dominance contrast, and the genomic-prediction-accuracy finding) exist only as figures (Figs 1–7) and text, captured as NOT_AVAILABLE pointer rows in `candidate_results.csv`. No per-cycle numeric gain values are tabulated.

**Code availability:** Public. Simulation and analysis scripts are on GitHub (`jeanlucj/PurgingBySelfingSimulations`, stated in the paper's Data-availability section). No empirical data used or generated.

**Closest current AI4B template:** A recurrent genomic-selection scheme-comparison case, distinctive for (i) coupling a fitness-based founder simulator (SLiM) with a breeding-program simulator (BSL), (ii) a directional-dominance genetic-load model rather than the usual additive model, and (iii) a purging/selfing decision. It complements the ADAM GS-deployment cases (Tessema2020, Liu2019) but adds explicit deleterious-load purging and a genomic-prediction-accuracy-degradation mechanism; no existing template combines these.

**AI4B category (A/B/C):** B/C, leaning C — a decision among three schemes whose "winner" is conditional and where the scientifically important content is a set of trade-offs and a cautionary mechanism (directional dominance + reduced Ne + reduced training/candidate relatedness) rather than a single dominant recommendation.

**Difficulty:** Hard. Two coupled simulators, a directional-dominance genetic-load model, mostly figure-based results, a counter-intuitive "favorable-allele frequency up **and** deleterious-homozygote frequency up" paradox (explained by drift/fixation at reduced Ne), and an accuracy-degradation mechanism the agent must surface. The case tests whether the agent recognises that inserting a selfing/purging generation can *lower* genomic-prediction accuracy over cycles, that standard additive-model simulations overestimate achievable gain relative to directional dominance, and that the plain Self scheme purges better (lower inbreeding depression) than Self+.

**Main value for AI4B:** Tests whether the agent treats a purging/selfing decision as a multi-objective trade-off rather than "more purging is better." Specifically whether it (i) warns that a selfing generation reduces training/candidate relatedness and therefore genomic-prediction accuracy, making purging effective only in the first cycle; (ii) recognises that the additive gene-action assumption common in breeding simulations overstates gain relative to the realistic directional-dominance model; and (iii) prefers the plain Self scheme over Self+ for purging, correctly reasoning that Self+'s higher inbreeding depression reflects a *less inbred* population, not worse purging.

## Missing information
- **No per-cycle numeric gain values.** The genetic-gain, allele-frequency and deleterious-homozygote trajectories exist only as figures (Figs 1–7); only Table 2 (inbreeding depression) is tabulated. `mean`/`sd`/`se`/`ci` are blank for the NOT_AVAILABLE pointer rows.
- **Genomic-prediction-accuracy values** are described qualitatively (accuracy lower with selfing; purging effective only in cycle 1) but not tabulated per cycle/scheme.
- **Table 1 mutation parameters** (exact s and h per gene region, deleterious frequencies) are described structurally; the full per-region numeric table is not transcribed into a machine-readable file (captured descriptively in `context.txt`).
- **Supplementary Fig. 1** (inbreeding trajectory, used in the Discussion to explain the Self vs Self+ difference) was not captured as a standalone file.
- No random **seed** values reported (24 replicates; `seed_count` blank in `candidate_results.csv`).
- The simulated genome is acknowledged to differ substantially from the real cassava genome; results are described by the authors as "instructive" rather than quantitatively transferable.
