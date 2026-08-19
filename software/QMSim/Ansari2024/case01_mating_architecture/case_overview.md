# Case overview — QMSim_Ansari2024_mating_architecture

- **Case name:** Genomic prediction accuracy under different mating designs and genetic architectures (Ansari et al. 2024)
- **Simulation software:** QMSim (forward-in-time population + genome simulation; historical population to LD/mutation-drift equilibrium, then recent generations under each mating design); marker-effect estimation and GEBV computed externally in R (Bayesian BayesB-type whole-genome regression + ridge-regression BLUP)
- **Species:** Generic/unspecified livestock species (simulation study; population and genome simulated de novo)
- **Breeding program type:** Genomic-prediction / genomic-selection reference design study; discrete non-overlapping generations produced under alternative mating designs; single chromosome; reference (training) vs validation split
- **Decision variable:** Which mating design to impose on the population from which the genomic-prediction reference and validation sets are drawn
- **Candidate levels:** 5 mating designs — random, positive assortative, negative assortative, minimized inbreeding, maximized inbreeding (min/max-inbreeding allocations obtained by simulated annealing, T0=0.5, cooling 0.9); each crossed with a full factorial of 3 marker densities (350/650/950) x 3 QTL numbers (50/150/200) x 3 heritabilities (0.05/0.30/0.60)
- **Primary metric:** Genomic-prediction accuracy in the validation population (AV) = correlation between true breeding value and GEBV
- **Secondary metrics:** Prediction accuracy in the reference/training population (AT); regression coefficient b of true breeding value on GEBV (unbiasedness diagnostic, b near 1 = unbiased)
- **Input images:** None — the source contains no design-only schematic; all figures are results figures and are held reviewer-only
- **Input completeness:** High — genome structure (1 chr, 100 cM), marker/QTL/heritability factor levels, QTL effect distribution (gamma shape 0.4), mutation rate, phenotypic variance, historical + recent population demography, reference/validation split, mating-design definitions, mate-allocation search settings, prediction models, and replication (20) are all specified.
- **Literature result completeness:** High — Tables 1-5 give AT, AV and b (mean + SE) for all 135 design-by-architecture combinations (405 result rows, all REPORTED_EXACT); Figures 1-4 give the comparative accuracy plots. (Four source cells had a printed missing-decimal typo, recovered and flagged in the CSV.) Tables 6-7 (LD r^2) are descriptive and not transcribed.
- **Code availability:** No public repository provided by the authors. Simulation engine QMSim is public; whole-genome regression via standard methods/packages (BayesB-type Bayesian regression, RR-BLUP) is described but not archived.
- **Closest current AI4B template:** Mate-allocation / mating-design comparison cases affecting downstream genomic evaluation; closely related to QMSim_Zhao2023_pig_mating (mating-scheme choice under genomic selection) but here the objective is prediction accuracy/unbiasedness rather than a gain-vs-inbreeding frontier.
- **AI4B category (A/B/C):** C — multi-factor optimisation over a discrete decision variable with a factorial architecture sweep; the agent must return a design choice and characterise a design × architecture interaction.
- **Difficulty:** Complex — 135 scenarios, three interacting factors, three reported metrics per scenario, two whole-genome-regression methods, and a simulated-annealing mate-allocation step for two designs; the correct answer includes both the winning design and the finding that its superiority is stable across architectures while absolute accuracy tracks heritability and marker density.
- **Main value for AI4B:** Tests whether the agent recognises that the mating design imposed on a population is not just an inbreeding/gain lever but also changes genomic-prediction accuracy, that positive assortative mating maximises accuracy and unbiasedness via increased homozygosity and marker-QTL LD, and that this ranking is stable across genetic architectures even though absolute accuracy rises with heritability and marker density (and is largely insensitive to QTL number). Complements gain/inbreeding-focused mating cases with a prediction-accuracy-focused decision.

## Missing information
- The target species is not specified; the study is a generic livestock simulation.
- Exact random-number seeds are not reported (20 replicates; Mersenne-Twister generator named, seed values not given).
- No public code repository; the QMSim parameter files and R prediction scripts are described but not archived.
- Tables 1-5 report AT, AV and b as mean +/- SE over 20 replicates but do not report SD or CIs (SD/CI columns left blank in candidate_results.csv).
- Four source table cells were printed with a missing decimal point (recovered with high confidence and flagged in the CSV `notes`); the authors' intended values are inferred, not independently confirmed.
- Some historical-population and prediction-model details follow cited prior studies rather than being fully restated in this paper.
