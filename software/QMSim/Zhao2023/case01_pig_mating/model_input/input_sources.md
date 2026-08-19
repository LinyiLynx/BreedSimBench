# Input provenance — QMSim_Zhao2023_pig_mating

Source article: Zhao F, Zhang P, Wang X, Akdemir D, Garrick D, He J, Wang L.
"Genetic gain and inbreeding from simulation of different genomic mating schemes for
pig improvement." Journal of Animal Science and Biotechnology 2023;14:87.
DOI: 10.1186/s40104-023-00872-x. PMCID: PMC10262571. License: CC BY 4.0.

All model-input content is drawn from the article's Background and Materials-and-Methods
sections (study design, genome/trait parameters, selection and mating definitions, evaluation
criteria). No result values, no author recommendation, and no scheme ranking are included in
the model-input package.

| Model-input file | Content | Source location in article |
|---|---|---|
| prompt.txt | Decision task: choose one of 7 mating schemes after genomic selection | Background; Methods "Traditional mating schemes", "Genomic mating schemes", "Breeding Schemes" |
| context.txt | Simulation engine, genome/trait parameters, selection/mating structure, evaluation criteria, assumptions | Methods "Simulation data", "Genomic mating schemes", "Evaluation criteria", "Breeding Schemes", Table 1 |
| optimization_task.json | Structured task specification (17 fields) | Methods (all subsections) |
| image_01_breeding_scheme.png | Technical workflow schematic (Fig. 1) | Fig. 1 "Technical schematic of the simulation study" |

## Genome / simulation parameters used (from Table 1 and Methods)
- 18 autosomes x 100 cM; 1,700 SNP/chr (30,600 total); 17 QTL/chr (306 total); biallelic, evenly spaced.
- 3 additive traits, phenotypic variance 1000; heritability factor 0.1 / 0.3 / 0.5; QTL gamma shape alpha=0.4.
- Marker & QTL mutation rate 2.5e-5 (historical population).
- 30 sires + 900 dams selected each generation; litter size 10; 5 discrete generations; 5 replicates.
- Reference population = previous two generations; GEBV via BayesB.
- GM optimal mate allocation via TrainSel (30 sires, 900 dams, 900 combinations, GA size 200, 800 iterations).

## Input-image justification (leak review)
image_01_breeding_scheme.png reproduces the paper's Fig. 1 workflow schematic. It shows only
the pipeline structure — simulate base population; select candidate parents; optimal-solution
mate allocation; mating list; simulate progeny; compare schemes; looped over five generations,
with side labels "Genomic selection" and "Genomic mating". It contains NO numeric results, NO
comparison of the mating schemes, and NO indication of which scheme is best. It is therefore
design-only and leak-free, consistent with the schematic-figure policy applied to other cases.

## Leak-avoidance confirmation (EXCLUDED content — categories only, no values)
The following categories are DELIBERATELY WITHHELD from the model-input package and appear
only in the literature_reference (reviewer) package:
- The per-scheme, per-heritability rates of genetic gain (dG) and rates of inbreeding (dF)
  (Table 2).
- The empirical Large White population mean GEBV and mean pedigree inbreeding per scheme
  (Table 3).
- The genetic-trend and inbreeding-trajectory plots per heritability (Figs. 2-5).
- The authors' identification of which mating scheme(s) achieve the best gain-vs-inbreeding
  balance, and the direction/size of any scheme-vs-scheme differences.
- Any statement of whether genomic mating outperformed the traditional schemes, and by how much.

No numeric result, ranking, percentage difference, or recommendation text is embedded anywhere
in the model-input files above.
