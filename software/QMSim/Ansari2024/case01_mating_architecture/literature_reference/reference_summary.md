# Literature reference summary — QMSim_Ansari2024_mating_architecture

**REVIEWER-ONLY.** Contains the full results, ranking, and author recommendation. Do NOT expose
any of this to the model under test.

## Source

Ansari S, Ghavi Hossein-Zadeh N, Shadparvar AA. **Genomic predictions under different genetic
architectures are impacted by mating designs.** *Veterinary and Animal Science* 2024;25:100373.
DOI: 10.1016/j.vas.2024.100373 · PMCID: PMC11260037 · License: CC BY.
Affiliation: Department of Animal Science, University of Guilan, Rasht, Iran.

## The decision the paper answers

Which of five mating designs — **random, positive assortative, negative assortative, minimized
inbreeding, maximized inbreeding** — imposed on a simulated livestock population gives the most
accurate and least biased genomic predictions (GEBV), and how that answer depends on trait
heritability, number of QTL, and marker density.

## Headline result (the answer)

1. **Positive assortative mating is the best design.** It gave the **highest** genomic-prediction
   accuracy across the whole factorial (validation accuracy ranging **0.733 ± 0.003 to
   0.966 ± 0.001**; mean validation accuracy **0.891**) and produced **unbiased** regression
   coefficients of true breeding value on GEBV (b near 1).

2. **Negative assortative mating is the worst design.** It gave the **lowest** accuracy
   (validation accuracy ranging **0.680 ± 0.011 to 0.899 ± 0.003**; mean validation accuracy
   **0.793**).

3. **Ranking (mean validation accuracy AV, this reviewer's recomputation from Tables 1-5):**
   positive assortative (0.891) > minimized inbreeding (0.857) > maximized inbreeding (0.831)
   ~= random (0.829) > negative assortative (0.793).

4. **Author recommendation (verbatim intent):** it is *suggested to implement positive
   assortative mating in genomic evaluation programs to obtain unbiased genomic predictions with
   greater accuracy.*

## How the answer depends on genetic architecture (interaction findings)

5. **Heritability:** for all mating designs, accuracy **increased** as heritability rose
   (0.05 -> 0.30 -> 0.60).

6. **Marker density:** for all mating designs, accuracy **increased** as marker density rose from
   350 to 950 markers (denser panels raised marker-QTL LD). The accuracy gain for the positive
   assortative design with denser markers was especially pronounced.

7. **Number of QTL:** the authors report that genomic accuracy showed **no obvious variation** as
   the QTL number increased from 50 to 200 (the trait's polygenicity had little effect over the
   range tested). (Note: this reviewer's per-cell means show a very slight upward drift with QTL
   number, but the authors characterise the QTL-number effect as negligible.)

8. **Stability of ranking:** the superiority of positive assortative mating (and inferiority of
   negative assortative mating) held **across all** heritability, QTL-number, and marker-density
   levels — the ranking of designs was stable across genetic architectures, even though the
   absolute accuracy of every design shifted with architecture.

## Mechanistic interpretation given by the authors

9. Positive assortative mating (like mated with like) enhances within-locus homozygosity and
   increases linkage disequilibrium between loci, generating more genetic and phenotypic variation
   in progeny; this stronger, more structured genetic signal is what raises genomic-prediction
   accuracy. Negative assortative mating (like mated with unlike) tends to generate intermediate
   progeny and reduce variation, lowering accuracy.

## Quantitative record

The full 135-combination table (5 designs × 3 marker densities × 3 QTL numbers × 3
heritabilities), giving reference accuracy (AT), validation accuracy (AV), and regression
coefficient b — each with its standard error — is in `candidate_results.csv` (405 rows). Source
Tables 6-7 (linkage-disequilibrium r^2 summaries) are descriptive and were not transcribed into
the candidate table.

## Category / difficulty (reviewer note)

- **AI4B category: C** (multi-factor optimisation over a discrete decision variable with a
  factorial architecture sweep; the model must return a design choice *and* characterise a
  design × architecture interaction, not just a single winner).
- **Difficulty: Complex.** 135 scenarios, three interacting factors, three reported metrics per
  scenario, two whole-genome-regression methods, and a simulated-annealing mate-allocation step
  for two of the designs. The correct answer includes both the winning design and the finding that
  its superiority is stable across architectures while absolute accuracy tracks heritability and
  marker density.
