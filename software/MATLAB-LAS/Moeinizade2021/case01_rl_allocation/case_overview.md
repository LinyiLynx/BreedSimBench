# Case overview: MATLAB-LAS_Moeinizade2021_rl_allocation

**Case name:** Reinforcement-learning allocation of a fixed breeding budget across generations in genomic selection (maize)

**Simulation software:** Custom stochastic breeding simulator implemented in MATLAB (R2021-a), built on the authors' look-ahead selection (LAS) framework (Moeinizade et al. 2019, G3 9:2123-2133). NOT AlphaSimR, MoBPS, QMSim, or any off-the-shelf breeding-simulation package. The across-generation allocation decision is optimized with a value-based reinforcement-learning / Markov-Decision-Process layer (random-forest value-function approximation + backward greedy policy) wrapped around the LAS breeding simulation.

**Species:** Maize (*Zea mays*); 369 inbred lines, 1.4M SNPs reduced to 10,000 haplotype-block markers across 10 chromosomes; initial population = 200 of the 369 lines. Marker effects and recombination rates from Moeinizade et al. (2019).

**Breeding program type:** Recurrent genomic-selection line-breeding program over a fixed, finite horizon (5 generations) under a fixed total resource budget, with dynamic (state-dependent) resource allocation.

**Decision variable:** The per-generation budget allocation (b1, b2, b3, b4, b5) = number of progeny (population size) produced in each of the 5 generations, subject to a fixed total budget sum(b_t) = 1000 units (1 unit = 1 progeny). The allocation is chosen dynamically after observing the current population state.

**Candidate levels:** Per-generation action set A = {50, 100, 150, 200, 250, 300, 350} progeny, with at most 10 crosses per generation. The evaluation contrasts a reinforcement-learning-optimized allocation against an even-allocation baseline (200 units per generation).

**Primary metric:** Maximum genomic estimated breeding value (GEBV) in the final generation (T=5), summarized as a cumulative distribution function across replicate simulations (GEBV of an individual = sum of genome-wide marker effects).

**Secondary metrics:** Average GEBV of the top-50 individuals in the final generation; the shape of the per-generation budget allocation (early vs middle vs late spending).

**Input images:** 1 -- `model_input/image_01.png` = Figure 2 of the paper, "The simulation flowchart" (initial population -> calculate state -> choose action b_t -> look-ahead selection -> reproduction -> loop until t>=T). Method/flow diagram only; contains loop/iteration variables (t=1, t>=T) and no GEBV values or results. Verified leak-free by media check.

**Input completeness:** High. Engine (custom MATLAB/LAS), genome and marker data (369 maize lines, 10,000 haplotype-block markers, 10 chromosomes, initial pop 200), the MDP formulation (state = current max GEBV, potential matrix C from an integer-linear-program resource-vs-time trade-off, remaining budget; action = per-generation budget), the full action set and crossing constraint, the solution method (value-based RL with random-forest value approximation and a backward greedy policy), the metrics (final-generation max GEBV CDF; top-50 average), the even-allocation baseline, and replication (300 independent simulations per strategy) are all specified from the Methods/Simulation-Settings. Sufficient to reproduce the decision problem.

**Literature result completeness:** Moderate. The headline comparison (optimal vs even allocation) and the optimal-allocation shape are reported graphically (cumulative distribution functions in Fig. 4; per-generation histograms in Fig. 5) rather than as tabulated numbers, so the answer is qualitative/shape-based and read from figures. The only exactly tabulated numbers are the random-forest value-model out-of-bag mean-square errors (model-fit diagnostics, not breeding outcomes) and the sample potential-matrix (C) magnitudes (illustrative, not the comparison). The authors' recommendation and its horizon/budget dependence are stated in the Results/Conclusion (p12).

**Code availability:** No public code repository is provided with the paper. The simulator is custom MATLAB (R2021-a) on the LAS framework; the MDP, state/action definitions, random-forest value approximation, backward greedy policy, and case-study data (Moeinizade et al. 2019 maize dataset) are specified in the Methods, so the approach is reproducible from the description (though re-implementation effort is non-trivial).

**Closest current AI4B template:** Budget/resource-allocation optimization cases (e.g., AlphaSimR_Jannink2023_bayesian_budget and breedSimulatR_Diot2023_bayesian_budget for resource-constrained allocation; MoBPS_Hassanpour2024_resource_allocation for allocation across a program). Distinct feature here: the decision is a SEQUENTIAL, dynamic (state-dependent) allocation across a finite horizon framed as an MDP and solved by reinforcement learning -- the answer is a spending policy across generations, not a single parameter value.

**AI4B category:** B (sequential resource-allocation optimization under a fixed budget and finite horizon).

**Difficulty:** Complex. The decision is a 5-step dynamic policy (not a single value), framed as a Markov Decision Process with a learned value function; the correct answer is a spending SHAPE across the five generations plus a comparison against even allocation, and the recommendation's strength depends on the horizon length and total budget. Requires reasoning about building genetic diversity early versus exploiting it near the deadline.

**Main value for AI4B:** Tests whether the agent can reason about SEQUENTIAL, state-dependent resource allocation under a fixed total budget and a hard deadline -- i.e., whether it recognizes that spreading a budget evenly across generations is a naive baseline and that a dynamic, horizon-aware allocation (balancing early diversity-building against late exploitation) can do better, and whether it can articulate how that trade-off depends on the horizon and budget. A strong discriminator of multi-step planning and constraint-aware reasoning, distinct from single-parameter optimization cases.

## Missing information
- The headline optimal-vs-even comparison and the optimal per-generation allocation shape are presented only graphically (Figs. 4-5); no per-generation allocation means or per-percentile GEBV differences are tabulated in the text.
- Standard deviations / standard errors and exact percentile values of the final-generation GEBV distributions are represented as CDFs (Fig. 4) rather than tabulated.
- The look-ahead selection internals (exact recombination-frequency computations, objective weighting) are summarized by reference to Moeinizade et al. (2019) rather than fully restated.
- No public code repository; parameter values and the trained value models are not provided in code form.
- The published version of record (Elsevier, Intell. Syst. Appl. 14:200076) is behind a bot wall; the archived source PDF is the openly licensed arXiv preprint (arXiv:2107.10901) of the same work.
