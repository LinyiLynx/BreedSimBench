# Reference summary — QMSim_Zhao2023_pig_mating (REVIEWER ONLY)

Source: Zhao F, Zhang P, Wang X, Akdemir D, Garrick D, He J, Wang L. "Genetic gain and
inbreeding from simulation of different genomic mating schemes for pig improvement."
Journal of Animal Science and Biotechnology 2023;14:87. DOI 10.1186/s40104-023-00872-x.
PMCID PMC10262571. License CC BY 4.0.

## What the study decided
Which mating scheme to apply to genomically selected parents so that a pig breeding program
keeps making genetic progress while controlling inbreeding. Seven schemes were compared:
three traditional (random RAND, positive assortative P_ASSORT, negative assortative N_ASSORT)
and four genomic-mating (GM) variants formed by {gain-focused, inbreeding-focused} x
{SNP-based G, ROH-based G_ROH}: GM_G_Gain, GM_G_Inb, GM_GROH_Gain, GM_GROH_Inb.

## Design (recap)
- Engine: QMSim builds the historical/foundation + initial reference populations; R scripts
  (rrBLUP, optiSel, TrainSel, BayesB) run prediction, mate allocation, and evaluation.
- Genome: 18 chr x 100 cM; 30,600 SNP (1,700/chr); 306 QTL (17/chr); QTL gamma shape 0.4.
- 3 additive traits, phenotypic variance 1000; heritability factor h2 = 0.1 / 0.3 / 0.5.
- 30 sires + 900 dams selected each generation by truncation on GEBV; litter size 10;
  5 discrete generations; 5 replicates; reference = previous two generations.
- External validation on a real purebred Large White pig population (litter size 16).

## Headline findings (reviewer answers — DO NOT put in model input)
1. Genomic mating after genomic selection outperformed genomic selection followed by
   traditional mating: GM achieved higher rates of genetic gain (dG) and/or lower rates of
   inbreeding (dF) than the traditional schemes across heritabilities.
   Quantitatively (Table 2, simulation): the four GM schemes reached 0.2%-6.2% more dG than
   random mating and 4.5%-10.8% more than negative assortative mating; GM dF was 38.3%-170.8%
   lower than positive assortative mating, and the inbreeding-focused GM schemes
   (GM_GROH_Inb, GM_G_Inb) were 14.8%-29.2% lower than random mating.
2. ROH-based relationship matrix, gain-focused (GM_GROH_Gain) gave the highest genetic gain.
   At h2=0.1 its per-generation gain (9.296) was the highest of all schemes; dG of
   GM_GROH_Gain was 2.7% higher than positive assortative and 2.8% higher than GM_G_Gain.
3. Positive assortative mating (P_ASSORT) produced the largest dF (fastest inbreeding) at every
   heritability and is discouraged in practice.
4. Inbreeding-focused GM schemes (GM_*_Inb) gave the strongest inbreeding control.
5. Empirical Large White data (Table 3) confirmed the pattern: GM_GROH_Gain gave the largest
   mean GEBV; GM with ROH-based GRM was more efficient than traditional schemes.
6. The result is a trade-off frontier, not a single winner: GM computes a set of optimal
   (gain, inbreeding) solutions and the breeder selects along it (see Fig. 2).

## Author recommendation
Breeders should consider using genomic mating (particularly ROH-based, gain-focused for maximum
gain, or inbreeding-focused for tighter inbreeding control) for genetic improvement of pigs,
in preference to traditional mating after genomic selection.

## Where the numbers live
- Table 2 (p8): simulation dG and dF, all 7 schemes x 3 heritabilities (mean +/- SD, 5 reps).
- Table 3 (p11): empirical Large White mean GEBV and mean F_ped per scheme (mean +/- SD).
- Figs 3-5: genetic-trend and pedigree-inbreeding trajectories over 5 generations at h2=0.1/0.3/0.5.
- Fig 2: the GM optimal-solution (gain vs inbreeding) frontier.
All extracted values are in candidate_results.csv (56 rows, all REPORTED_EXACT).

## Category / difficulty (reviewer note)
AI4B category C (multi-factor mating-scheme optimization with a gain-vs-inbreeding trade-off and
an OCS/GM-style objective). Difficulty: Complex — 7 schemes x 3 heritabilities x 2 relationship
matrices, dual objectives, and a Pareto-style answer set rather than a single best option.
