# Source manifest — SeqBreed_RamirezAyala2024_crossing_and_chip

## Publication

- **Title:** Evaluating Genomic Selection in beef cattle: insights from computer simulations using real SNP data
- **Authors:** Luis Carlos Ramírez Ayala; Jorge Leno-Colorado; Laura M. Zingaretti; Elena Ramón Gurrea; Yuliaxis Ramayo-Caldas; Miguel Pérez-Enciso
- **Affiliations:** Centre for Research in Agricultural Genomics (CRAG), CSIC-IRTA-UAB-UB, Bellaterra, Spain; IRTA, Torre Marimon, Caldes de Montbui, Spain; IDIBELL, L'Hospitalet de Llobregat, Spain
- **Journal:** Revista Investigaciones y Estudios – UNA 2024; 15(2): 35–50 (16 pp.)
- **DOI:** 10.57201/ieuna2424208
- **e-ISSN:** 2709-0817
- **PMCID:** none (journal not indexed in PubMed Central / Europe PMC)
- **Open access / license:** Yes — CC BY 4.0 (author-retained; journal is diamond/gold OA)
- **Language:** Article **body is English**; a parallel Spanish "Resumen" (abstract) and
  Spanish figure captions are also present.

## Simulation engine

- **SeqBreed** (Pérez-Enciso, Zingaretti, Mancuso & de los Campos 2020) — a **Python**
  forward-in-time simulator seeded with **real high-density SNP haplotypes**. It drops causal
  variants onto real genomes, simulates arbitrary crossing/mating schemes across generations,
  and performs genomic prediction (**GBLUP**, VanRaden 2008 genomic relationship matrix)
  internally.
- **NOTE — engine correction:** this case was initially queued under the label "QMSim"; the
  paper's Methods make clear the simulator is **SeqBreed, not QMSim**. The case was relocated to
  a dedicated `SeqBreed/` engine folder and the case ID set to
  `SeqBreed_RamirezAyala2024_crossing_and_chip`. A `MOVED_README.md` pointer remains at the old
  `QMSim/QMSim_RamirezAyala2024_beef_crossing/` path.
- Founder genotypes were QC'd (autosomal only; call rate ≥75%; MAF ≥1%; individuals with >5%
  missing removed; PCA outlier removal) and **imputed with BEAGLE 4.1**; allele frequencies and
  Fst were computed in **PLINK v1.9**.

## Files in this `source/` tree

| File | Description | Size (bytes) |
|---|---|---|
| paper.pdf | Full text (publisher PDF, CC BY 4.0) | 427079 |
| supplementary/ | (empty — no supplementary files are distributed for this article) | — |

**No supplementary files exist.** The journal does not host a PMC record and distributes no
supplementary data/figure assets; the `supplementary/` directory is intentionally empty. All
case figures were rendered directly from `paper.pdf` and autocropped at 300 DPI into
`literature_reference/result_figures/`.

## Founder / input data provenance (described in paper, not redistributed here)

- **Founder SNP genotypes:** WIDDE database (~777K SNP before QC); 8 breeds downloaded (Angus,
  Brangus, Brahman, Hereford, Nelore, Red Angus, Senepol, Santa Gertrudis). Base populations
  used: **ANG** = Angus (taurine, N=52 after QC) and **IND** = Brahman + Nelore (generic zebu,
  N=77 after QC).
- **Causal-variant source:** Animal QTLdb (200 causal SNP/trait; top-10% Fst within <1 Mb of a
  QTL). These external databases are cited in the paper and are not re-hosted in this case tree.

## Code availability

No public code repository was provided by the authors for this study's specific scripts. The
**SeqBreed** engine itself is publicly available (Pérez-Enciso et al. 2020; GitHub/PyPI). PLINK
v1.9 and BEAGLE 4.1 are public third-party tools. QMSim is **not** used.

## Retrieval report

```json
{
  "pdf":  { "ok": true,  "source": "publisher PDF (CC BY 4.0)", "doi": "10.57201/ieuna2424208", "bytes": 427079 },
  "supp": { "ok": true,  "files": [], "reason": "no supplementary assets distributed; no PMC record" },
  "code": { "ok": false, "reason": "no study-specific repository provided by authors; SeqBreed engine itself is public" }
}
```

## Case build notes

- Engine, decision task (two coupled choices: crossing scheme × SNP-chip design), factor levels,
  simulation design, trait genetic architecture, and metric *definitions* were placed in the
  leak-free model-input package (`model_input/`).
- The paper contains **no design-only schematic**; Figure 1 is a founder-population PCA
  (descriptive, appears in Results) and Figures 2–4 are predictive-ability result plots.
  Therefore `model_input/` contains **no image**, and all four figures are held reviewer-only in
  `literature_reference/result_figures/`.
- All predictive-ability values, the chip ranking, the crossing-scheme ranking, the combined
  recommendation, and the trait-dependent nuance are held reviewer-only in
  `literature_reference/`.
- Marginal (global) PA values are reported in the text/figures as exact points and captured in
  `literature_reference/candidate_results.csv` (6 rows `REPORTED_EXACT`); per-trait × chip ×
  scheme PA is presented only as boxplots (Figure 2) with no numeric table (3 rows
  `NOT_AVAILABLE`, pointing to the figure).
