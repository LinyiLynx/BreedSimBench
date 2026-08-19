# Source manifest — AlphaSimR_Seck2024_rice_cycletime

- **Citation:** Seck F, Prakash PT, Covarrubias-Pazaran G, Gueye T, Diédhiou I, Bhosale S, Kadaru S,
  Bartholomé J (2024). "Stochastic simulation to optimize rice breeding at IRRI." *Frontiers in Plant
  Science* 15:1488814.
- **DOI:** 10.3389/fpls.2024.1488814
- **PMCID:** PMC11563958
- **Engine:** AlphaSimR (Gaynor et al. 2021); genomic prediction RR-BLUP.
- **Open Access:** Yes — Europe PMC isOpenAccess = Y, license CC BY.

## Files archived under source/
- `paper.pdf` — full-text OA PDF (6,371,602 bytes) from Europe PMC render endpoint (PMC11563958).
- `supplementary/` — the four main figures as JPG + GIF (fpls-15-1488814-g001..g004) and
  `DataSheet1.pdf` (Supplementary Material: Tables S1–S2, Figures S1–S6), from the Europe PMC
  supplementaryFiles ZIP.
- `code_repository/` — result-free author simulation source exported from the immutable Git commit
  `e2ddc7e0bce40e989fe8a53c6df0b18530f7a173`.
- `closed_book_assets/seck2024_one_rice_commit_e2ddc7e.tar.gz` — the same Git tree as a sealed,
  result-free execution asset; SHA-256
  `f3c128f6a6d1fbff54be2f001486c5eb3b100cb50c358a7501f80c4f342c56c1`.

## Figure usage
- Figure 1 (scheme diagram) extracted from the PDF (page 3, embedded PNG xref 79, 2499x1564) and used,
  leak-free, as `model_input/image_01.jpg`.
- Figure 2 (genetic-value trends; page 6, xref 133) and Figure 3 (accuracy + variance; page 8, xref 157)
  extracted at full resolution to `literature_reference/result_figures/` as result figures.

## Code availability
- The paper's Data Availability statement links the author repository
  `https://github.com/fallseck/IRRI-OneRice-Simulation`.
- The archived tree is fixed at commit `e2ddc7e0bce40e989fe8a53c6df0b18530f7a173` (commit time
  2024-08-29T00:42:22Z). It contains eleven method/input files and no precomputed result table,
  plot, winner, ranking, `.RData`, or `.rds` output.
- The exact source is authoritative for simulation event order and AlphaSimR calls; the paper remains
  authoritative for the reported evaluation horizons and aggregation.

## Retrieval report (fetch harness)

```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC11563958?pdf=render", "bytes": 6371602},
  "supp": {"ok": true, "files": ["fpls-15-1488814-g001.jpg","fpls-15-1488814-g002.jpg","fpls-15-1488814-g003.jpg","fpls-15-1488814-g004.jpg","fpls-15-1488814-g001.gif","fpls-15-1488814-g002.gif","fpls-15-1488814-g003.gif","fpls-15-1488814-g004.gif","DataSheet1.pdf"]},
  "code": {
    "ok": true,
    "url": "https://github.com/fallseck/IRRI-OneRice-Simulation",
    "commit": "e2ddc7e0bce40e989fe8a53c6df0b18530f7a173",
    "files": 11,
    "contains_results": false,
    "archive_sha256": "f3c128f6a6d1fbff54be2f001486c5eb3b100cb50c358a7501f80c4f342c56c1"
  }
}
```
