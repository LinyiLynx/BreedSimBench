# Input source manifest

Case: MoBPS_Hassanpour2024_resource_allocation
Source paper: Hassanpour A., Geibel J., Simianer H., Pook T. (2024/2025).
"Optimization of breeding program design through stochastic simulation with
evolutionary algorithms." *G3 Genes|Genomes|Genetics* 15(2):jkae248.
DOI: 10.1093/g3journal/jkae248. Open access (CC BY). PMCID: PMC11708219.
Simulation software: MoBPS (Pook et al. 2020).

## prompt.txt
Written from the paper's Materials and Methods (Step 0 problem definition,
Scenario 1 dairy scheme, constraints, objective function, Step 1 initialization,
Step 2 evaluation) and Figs 1-2. Framed as a leak-free optimization task: build
the dairy-cattle simulation and find the (x1, x2, x3) allocation that maximizes
m(x) = g(x) - 50*f(x) under the 10,000,000 EUR budget. Contains no identified
optimum, no result values, and no author conclusions. The optional class-variable
extension (x4, Scenario 3a/3b) is included as an OPTIONAL axis with its cost
constraints but no results.

## context.txt
Verbatim Materials-and-Methods excerpts with per-source [explanation] notes:
- Source 1: breeding design as a resource-allocation problem; simulator options (Intro).
- Source 2: definition of the optimization problem; variable types (Step 0).
- Source 3: the dairy-cattle scheme, trait, h2, and the three decision variables (Scenario 1).
- Source 4: budget/housing constraints and the objective function m = g - 50*f (Scenario 1).
- Source 5: budget scaling and initialization seed bounds (Step 1).
- Source 6: per-design evaluation by MoBPS with 100 replicates (Step 2).
- Source 7: optional binary class variable x4 and cost variants 3a/3b (Scenario 3).
- Source 8: per-simulation compute cost (~15 min, ~5 GB) (Computer hardware).
The identified optimum and all performance numbers are redacted to [results
omitted]. A NOT_REPORTED / INFERRED section points to the published scripts and
the previous study (Hassanpour et al. 2023) for the base-population/simulation
details not stated in the text.

## optimization_task.json
Structured decision problem: parameter_id = dairy_resource_allocation; three
decision variables x1 (test daughters), x2 (test bulls), x3 (selected sires) with
their types/units and initialization seed bounds; this is a continuous /
large-discrete search (not a fixed candidate list), so candidate_levels is
described as a bounded search over (x1, x2, x3) subject to the budget. Primary
metric = objective m = g - 50*f (maximize) after 10 generations; secondary metrics
= genetic gain g (sigma_a), inbreeding f (IBD kinship), and number of simulations
to convergence. The optional binary variable x4 (improved phenotyping, cost
variants 3a/3b) is listed under additional_decision_axes.

## image_01.png
Figure 2 of the paper: "A dairy cattle breeding scheme." Extracted by rendering
page 3 of source/paper.pdf at 300 DPI and cropping to the figure + caption region.
Shows the mating structure (test bulls x2 x cows -> test daughters x1; selected
sires x3) and the recycling of selected animals. This is the breeding program to
simulate; it contains no results.

## image_02.png
Figure 1 of the paper: "Procedure proposed for optimization via evolutionary
algorithm." A generic method flowchart of the iterative optimization loop
(Step 0 define problem -> Step 1 initialize -> Step 2 evaluate by simulation ->
Step 3 select settings -> Step 4 generate new settings -> Step 5 termination ->
Step 6 final assessment). Included because the task is an optimization problem and
this diagram clarifies one valid solving strategy. It is a generic procedure and
contains NO case-specific optimum or result values (verified). Using this exact
algorithm is optional; any search strategy is acceptable.

Note: both input images are workflow/procedure diagrams with no results. All
result figures (Figs 4-9) are in literature_reference/result_figures/, not here.
