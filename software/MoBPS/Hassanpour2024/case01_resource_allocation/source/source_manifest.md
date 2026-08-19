# Source manifest — MoBPS_Hassanpour2024_resource_allocation

**Paper:** Hassanpour A., Geibel J., Simianer H., Rohde A., Pook T. (2024).
"Optimization of breeding program design through stochastic simulation with
evolutionary algorithms." *G3: Genes|Genomes|Genetics* 15(1):jkae248.
**DOI:** 10.1093/g3journal/jkae248  **PMCID:** PMC11708219
**License (paper):** Open access, CC BY 4.0 (Oxford Academic / G3). Full PDF redistributable.
**License (code):** NonCommercial-NoDerivatives-NoDistribution — academic use only
(see `code/repo_link.txt`; this is NOT CC BY).
**Simulation software:** MoBPS (Modular Breeding Program Simulator), version 1.10.40.

## Files in this `source/` folder

| Path | Description | Provenance |
|------|-------------|------------|
| `paper.pdf` | Full open-access article (14 pages) | Europe PMC render PDF for PMC11708219 (`https://europepmc.org/articles/PMC11708219?pdf=render`) |
| `code/README.md` | Full repository README with step-by-step usage of the EA + Snakemake framework | GitHub repo `AHassanpour88/Evolutionary_Snakemake` (main) |
| `code/Snakefile` | Snakemake workflow tying together sampling → simulation → EA iterations | GitHub repo (main) |
| `code/scripts/sampleScript.r` | Draws the 600 initial designs; encodes the decision-variable ranges and the budget constraint | GitHub repo (main) |
| `code/scripts/simuScript.r` | Runs one MoBPS breeding-program simulation for a given design (base population, burn-in, 10 generations, objective) | GitHub repo (main) |
| `code/scripts/evoScript.r` | Evolutionary algorithm (kernel-regression-guided selection, mutation/recombination of designs) | GitHub repo (main) |
| `code/scripts/visualizeParameters.r` | Plots per-iteration parameter/optimum diagnostics | GitHub repo (main) |
| `code/Functions/cost_function.R` | Program cost = x1·(4000+1000·x4) + x2·3000 (used for the budget constraint) | GitHub repo (main) |
| `code/Functions/generate_new.R` | Generates new candidate designs (offspring) each iteration | GitHub repo (main) |
| `code/Functions/termination_criteria.R` | EA stopping rules | GitHub repo (main) |
| `code/config/config.yaml` | Master config: 4 parameters (`n_test`, `n_bull`, `n_bull_sel`, `MIR`), integer/binary flags, mutation probabilities, time/memory | GitHub repo (main) |
| `code/config/iterations.csv` | Per-iteration EA schedule (selection counts, offspring counts, up to 41 iterations) | GitHub repo (main) |
| `code/environment/environment.yaml` | Conda env spec (Snakemake ≥7.14, R ≥4.1, tidyverse, etc.) | GitHub repo (main) |
| `code/environment/installMoBPSOpti.sh` | Install script for MoBPS + RandomFieldsUtils + miraculix | GitHub repo (main) |
| `code/repo_link.txt` | Full repo URL, branch, commit, MoBPS version, code-license note, and list of what was / was not copied | Written for this case |
| `supplementary/publisher_figures/jkae248f1.jpg … jkae248f9.jpg` | The 9 published article figures as publisher JPGs | Europe PMC `supplementaryFiles` ZIP for PMC11708219 |

## Notes
- **No separate supplementary dataset exists for this paper.** The Europe PMC
  "supplementary files" for PMC11708219 are simply the 9 article figures
  (`jkae248f1`–`f9`) redistributed as image files; they are kept under
  `supplementary/publisher_figures/` for provenance only. The legible figures
  used in the packages are high-DPI page renders of `paper.pdf` (see
  `model_input/image_01.png`, `model_input/image_02.png`, and
  `literature_reference/result_figures/`).
- **Leak note for reviewers:** the paper's own repo `config/config.yaml` hard-codes
  the Scenario-1 optimum as `base_cost_ini: [2368, 175, 19, 0]` and
  `target: [2368, 175, 19, 0]`. These are answer values and appear here only
  because they are part of the authors' released source code (reviewer-facing
  `source/`). They are deliberately **absent** from every `model_input/` file.
  When adapting this case, do not copy config numeric defaults into a prompt.
- The dairy-cattle base-population setup and MoBPS calls live in
  `code/scripts/simuScript.r`; some low-level base-population parameters are
  inherited from the companion paper Hassanpour et al. 2023 (G3, jkad217) and are
  not fully restated in this article's text. This is recorded as "missing
  information" in `case_overview.md` and `model_input/context.txt`.
- The framework is simulator-agnostic in principle; this repo also ships two
  wheat examples (`script_wheathybrid/`, `script_wheatline/`) that are NOT part of
  this dairy case and were not copied.

## How to re-fetch (for provenance)
- Article + PDF: Oxford Academic, https://doi.org/10.1093/g3journal/jkae248
- OA record: Europe PMC, PMCID PMC11708219
  (`https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11708219/fullTextXML` for
  clean full text; `.../PMC11708219/supplementaryFiles` for the figure ZIP;
  `https://europepmc.org/articles/PMC11708219?pdf=render` for the PDF).
- Code: `https://github.com/AHassanpour88/Evolutionary_Snakemake` (branch main,
  commit e91dfbf), snapshot via
  `https://github.com/AHassanpour88/Evolutionary_Snakemake/archive/refs/heads/main.zip`.
