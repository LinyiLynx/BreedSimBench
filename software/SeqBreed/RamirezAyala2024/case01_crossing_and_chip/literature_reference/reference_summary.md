# Literature reference summary — SeqBreed_RamirezAyala2024_crossing_and_chip

**REVIEWER-ONLY.** Contains full results, ranking, and author recommendation. Do NOT expose to the
model under test.

## Source

Ramírez Ayala LC, Leno-Colorado J, Zingaretti LM, Ramón Gurrea E, Ramayo-Caldas Y, Pérez-Enciso M.
**Evaluating Genomic Selection in beef cattle: insights from computer simulations using real SNP
data.** *Revista investigaciones y estudios – UNA* 2024;15(2):35-50.
DOI 10.57201/ieuna2424208. CC BY 4.0. No PMCID. Affiliations: CRAG (CSIC-IRTA-UAB-UB) and IRTA,
Spain; IDIBELL, Spain. Corresponding: Pérez-Enciso / Ramírez-Ayala.

**Engine:** SeqBreed (Pérez-Enciso et al., 2020), Python real-SNP forward simulator + GBLUP —
not QMSim.

## The decision the paper answers

Two coupled choices for introducing genomic selection into a tropical zebu × taurine beef
crossbreeding program:
- **A. crossing scheme:** F1/terminal, grading up, or rotational.
- **B. 50k SNP-chip design:** Chip 1 (random), Chip 2 (allele-diff 0.09 Angus-vs-Indicus),
  Chip 3 (Chip 2 + Angus 0.2<MAF<0.8).
Metric: predictive ability (PA) = correlation between predicted and actual phenotype under GBLUP
cross-validation, across three traits (shear force, growth, tolerance).

## Headline result (the answer)

1. **Best crossing scheme = rotational.** Marginal PA = **0.38**, versus grading up **0.16** and
   F1/terminal **0.12** (source Figure 4 / text / abstract). The rotational scheme's genetic
   diversity across generations is credited with the higher accuracy.

2. **Best SNP chip = Chip 1 (50k random).** Marginal PA = **0.26**, versus Chip 2 **0.18** and
   Chip 3 **0.17** (source Figure 3 / text). Random SNP selection is the most effective panel;
   restricting SNP by between-breed allele-frequency differences (Fst) **does not** significantly
   improve PA — and the authors warn it "could even be detrimental."

3. **Combined recommendation:** use **random SNP selection + rotational crossing**. "Overall,
   Chip 1 (50k random SNP) and rotational crosses were identified as the most effective
   strategies, although variations were observed between traits."

## Trait-specific findings

4. Effects varied by trait. **Tolerance** (modelled with complete dominance, h2=0.40) had
   **significantly lower** PA than the additive traits, and for tolerance the differences among
   genotyping and breeding strategies were **less pronounced** (source Figure 2C). Shear force
   (h2=0.30) and growth (h2=0.24), both additive, showed the clearer chip/scheme differentiation
   (Figure 2A-B).

## Mechanistic interpretation given by the authors

5. Rotational crossing maintains genetic diversity/heterozygosity across generations, which
   supports higher predictive accuracy. Random SNP panels sample informative variation broadly;
   selecting SNP by between-breed frequency differences narrows informativeness for
   within-population prediction and does not help (and may hurt).

## Quantitative record

The six reported **marginal** PA values (3 chips + 3 crossing schemes) are transcribed in
`candidate_results.csv` as `REPORTED_EXACT`. Per-trait / per-combination PA values are shown only
as boxplots (Figure 2) with **no exact numeric table**, so they are recorded as `NOT_AVAILABLE`
(exact values) pointing to Figure 2. The paper's only numeric table (Table 1) is a sample summary,
not a results table.

## Category / difficulty (reviewer note)

- **AI4B category: C** — a joint (two-axis) optimisation over discrete decision variables
  (crossing scheme × SNP-chip design) with trait-dependent behaviour; the model must return a pair
  of choices plus a nuance about allele-frequency-based SNP selection and about the dominance trait.
- **Difficulty: Complex.** Real-SNP founder data, two coupled decisions, three traits with mixed
  inheritance, an atypical engine (SeqBreed), and a counter-intuitive result (the panel with the
  most between-breed-informative SNP is NOT best; random wins). The correct answer includes both
  the winning scheme and chip and the "don't over-engineer the SNP panel" caution.
