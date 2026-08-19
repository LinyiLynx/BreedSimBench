# Case overview — QMSim_Seno2018_dairy_gs

- **Case name:** Selection-strategy choice for genomic vs. conventional evaluation in a simulated dairy-cattle breeding program (QMSim, Seno et al. 2018)
- **Simulation software:** QMSim (Sargolzaei & Schenkel, 2009) for genome/phenotype simulation, with a Fortran 90 helper for strategy-specific selection and a spreadsheet economic model
- **Species:** Dairy cattle (Holstein)
- **Breeding program type:** Dairy recurrent selection with overlapping generations over a 25-year horizon; comparison of phenotypic, pedigree-BLUP, and single-step genomic evaluation
- **Decision variable:** Which selection strategy to adopt for milk yield
- **Candidate levels:** RS (random values), PS (phenotypic), Blup (pedigree-BLUP EBVs), GBlup (single-step genomic, 50K panel), GBlupi (single-step genomic, 50K then 6K + imputation). GBlup/GBlupi share identical genetic progress and differ only in genotyping cost.
- **Primary metric:** Genetic response for milk yield over the 25-year horizon (change in average breeding value), evaluated jointly with economic viability
- **Secondary metrics:** End-of-horizon mean inbreeding coefficient (F); net present value (NPV); internal rate of return (IRR); benefit-cost (B/C) ratio (discounted at 6.32%/yr); genotyping cost share
- **Input images:** None. The source has no design/workflow schematic; all three figures are results figures and are withheld from model input. `model_input/input_images/` is intentionally empty (documented in `input_sources.md`).
- **Input completeness:** High. Genome architecture, demography, selection design, all four strategies, replication, and the full economic framework (prices, requirements, discount rate) are specified. Minor gap: QTL/chromosome count differs between abstract (266) and methods (264).
- **Literature result completeness:** High. Genetic gain, inbreeding, and all three economic indicators are reported as exact point estimates per strategy in the text; trajectories shown in figures. No replicate-level SE/SD reported.
- **Code availability:** No custom code repository released. QMSim is public software (Sargolzaei & Schenkel 2009); the Fortran 90 selection helper and spreadsheet model are not distributed.
- **Closest current AI4B template:** Multi-strategy selection comparison with a genetic-gain + economic objective (livestock genomic-selection decision).
- **AI4B category:** B
- **Difficulty:** Medium
- **Main value for AI4B:** Exercises a realistic livestock decision that fuses genetic-gain, inbreeding, and multi-indicator ECONOMIC reasoning (NPV/IRR/B/C with discounting). Tests whether the agent can recognize (a) that evaluation-based strategies dominate random/phenotypic selection, (b) that the genomic advantage over pedigree-BLUP is small in a late-start (year-10) design, and (c) that the recommendation hinges on an economic hurdle (6.32% discount rate), where only Blup and GBlup/GBlupi clear it.

## Missing information
- **QTL per chromosome is inconsistent in the source:** the abstract states 266 QTL/chromosome; Materials & methods states 264 QTL/chromosome. Model input records this as "on the order of 264-266." Reviewers should treat exact QTL count as ambiguous.
- **No replicate-level dispersion:** the paper reports point estimates only; no standard errors, standard deviations, or confidence intervals across the 5 replicates are given for TBV gain, inbreeding, or the economic indicators (recorded NOT_AVAILABLE in the CSV).
- **Year-by-year trajectories** for TBV and F are only shown graphically (Figs. 1-2); only end-of-horizon values are tabulated in text.
- **Base genetic/phenotypic scale:** the trait genetic variance is given as 1.0 (standardized), and gains are reported on that scale; absolute milk-yield units (kg) are reconstructed in the economics via a Brazilian Holstein phenotypic SD, not given directly in the genetic-gain figures.
