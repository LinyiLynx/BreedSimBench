# Literature reference summary (REVIEWER-ONLY) -- MATLAB-LAS_Moeinizade2021_rl_allocation

> This package contains the published answers, result values, trade-offs, and source
> locations. It is for reviewers scoring AI4B's recommendation. It must NOT be given to
> the model as input.

Source: Moeinizade S, Hu G, Wang L (2022). "A reinforcement learning approach to resource
allocation in genomic selection." Intelligent Systems with Applications 14:200076.
DOI 10.1016/j.iswa.2022.200076. Archived from CC-licensed arXiv preprint arXiv:2107.10901 (2021).

1. Question. Over T=5 breeding generations with a fixed total budget B0=1000 (1 unit = 1
   progeny), how should the budget be allocated across generations (b1..b5, sum=1000; per-
   generation action set {50..350}, <=10 crosses/gen) to maximize the GEBV of the best
   individuals in the final generation? And does a learned (non-even) allocation beat spending
   the budget evenly (200/generation)?

2. Method. A custom MATLAB (R2021-a) breeding simulator built on look-ahead selection (LAS) is
   wrapped in a reinforcement-learning / Markov-Decision-Process framework. State = (max current
   GEBV, potential matrix C from an integer-linear-program resource-vs-time trade-off, remaining
   budget). The action-value function is approximated by a random forest per generation; a
   backward greedy policy learns the optimal action from the terminal generation back to the first.

3. HEADLINE RESULT. The reinforcement-learning "optimal allocation" strategy OUTPERFORMS the
   even-allocation baseline across almost all percentiles of the final-generation maximum-GEBV
   distribution (Fig. 4A). The margin is modest for the population maximum but is CONSISTENT
   across nearly all percentiles over the 5 generations; the authors note larger gains would be
   expected for longer horizons.

4. Secondary metric. When performance is scored by the average GEBV of the top-50 individuals
   (rather than the single best), the gap between the optimal and even strategies is WIDER
   (Fig. 4B) -- the learned allocation benefits the whole elite tail, not just the top individual.

5. OPTIMAL ALLOCATION POLICY (the recommended shape; Fig. 5 histograms across 300 sims):
   - Generation 1: spend around the AVERAGE (moderate up-front investment).
   - Middle generations (2-4): tend to spend LESS (conserve budget).
   - Final generation (5): spend almost HALF of the total budget (~500 of 1000).
   Interpretation: invest early to establish genetic diversity, economize in the middle, then
   invest heavily at the end to exploit the accumulated diversity and maximize terminal GEBV.

6. RECOMMENDATION (authors' conclusion). Rather than spreading resources evenly, invest in the
   first generation, spend a moderate amount in the middle generations, and invest the most in the
   final generation to exploit the best achievable performance. This dynamic, state-dependent
   allocation systematically improves genetic gain over even allocation.

7. Why the shape works. Early investment builds up favorable allelic combinations and diversity
   while it is still available; the middle generations do not need heavy spending because
   look-ahead selection preserves diversity; the terminal generation should spend all remaining
   budget because there is no future generation to save for (this is exactly the boundary
   condition that seeds the backward greedy policy).

8. Model-fit diagnostics (not breeding outcomes, but reported exactly). Random-forest value-model
   out-of-bag mean-square errors for generations 1-4 were 2.39, 2.41, 2.31, 2.25 respectively.
   Training sets ranged 1,500-6,000 state-action observations per generation; 28 predictors
   (action b, current max GEBV, remaining budget, and 25 entries of the potential matrix C).

9. Case-study data. 369 maize inbred lines; 1.4M SNPs reduced to 10,000 haplotype-block markers
   over 10 chromosomes; initial population = 200 randomly chosen lines; potential-matrix grid
   k=5, m=5. GEBV = sum of genome-wide marker effects. 300 independent simulations per strategy.

10. Illustrative C-matrix (Fig. 3, one sample). Best achievable GEBV rises toward more time and
    more resources; values shown ranged ~58.96 (least time/resource) to ~74.42 (most). The authors
    note genetic gain in a given generation is MORE sensitive to resources than to time. (This is
    an illustration of one state's potential matrix, NOT the optimal-vs-even comparison.)

11. Scope / limitation stated by authors. The improvement margin on the population maximum is not
    large for a 5-generation horizon; more improvement is expected for longer-term breeding. The
    method's value is the systematic, data-driven allocation policy rather than a large one-shot gain.

12. Relation to prior work. Extends look-ahead selection (Moeinizade et al. 2019, G3 9:2123-2133),
    which optimized selection and mating but could NOT optimize resource allocation across
    generations; this paper adds the allocation decision via RL.

13. Code / reproducibility. No public code repository is provided. The simulator is custom MATLAB
    (R2021-a) on the LAS framework; the MDP, state/action definitions, RF value approximation, and
    backward greedy policy are specified in the Methods, and the maize data derive from Moeinizade
    et al. (2019).

---
Category / difficulty (reviewer note): AI4B category B (sequential resource-allocation
optimization under a fixed budget and horizon). Difficulty: Complex -- the decision is a 5-step
dynamic policy (not a single value), framed as an MDP with a learned value function; the correct
answer is a spending SHAPE across generations (moderate-early, low-middle, high-final) plus the
claim that it beats even allocation, especially on the elite tail and over longer horizons.
Engine note: custom MATLAB LAS simulator, NOT AlphaSimR -- placed under the MATLAB-LAS engine
folder per user decision.
