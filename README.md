# BreedSimBench

BreedSimBench is a literature-derived benchmark of **breeding-program simulation** tasks. Each case asks a model or analyst to reconstruct a published simulation experiment from a closed-book prompt and breeding-scheme figure, then rank or optimize candidate designs. Published answers are included under `literature_reference/` so scoring can be reproduced.

This repository is organized by **simulation software**, then by publication, then by independently scoreable case.

## Snapshot

- Software families: **31**
- Publications: **80**
- Cases: **115**
- Answers: public (`literature_reference/`)
- Paper PDFs: not redistributed; every case keeps a `source/paper.url` (DOI when the publication has one)

| Software | Cases | Studies |
|---|---:|---:|
| [ADAM](software/ADAM/) | 2 | 2 |
| [APSIM-QU-GENE](software/APSIM-QU-GENE/) | 1 | 1 |
| [AlphaSimR](software/AlphaSimR/) | 55 | 20 |
| [AlphaSimR-MoBPS](software/AlphaSimR-MoBPS/) | 1 | 1 |
| [Blib](software/Blib/) | 1 | 1 |
| [ChromaX](software/ChromaX/) | 1 | 1 |
| [CustomFramework](software/CustomFramework/) | 1 | 1 |
| [DeltaGen](software/DeltaGen/) | 1 | 1 |
| [GOplan](software/GOplan/) | 1 | 1 |
| [MATLAB-LAS](software/MATLAB-LAS/) | 1 | 1 |
| [MoBPS](software/MoBPS/) | 6 | 6 |
| [POPSIM](software/POPSIM/) | 2 | 2 |
| [PyBrOpS](software/PyBrOpS/) | 1 | 1 |
| [QMSim](software/QMSim/) | 10 | 10 |
| [QuHybrid](software/QuHybrid/) | 1 | 1 |
| [QuLine](software/QuLine/) | 4 | 4 |
| [QuLinePlus](software/QuLinePlus/) | 2 | 2 |
| [QuMARS](software/QuMARS/) | 1 | 1 |
| [SIMplyBee](software/SIMplyBee/) | 1 | 1 |
| [SLiM](software/SLiM/) | 1 | 1 |
| [SelAction](software/SelAction/) | 7 | 7 |
| [SeqBreed](software/SeqBreed/) | 1 | 1 |
| [SimpleMating](software/SimpleMating/) | 1 | 1 |
| [XSim](software/XSim/) | 1 | 1 |
| [XSimV2](software/XSimV2/) | 1 | 1 |
| [ZPLAN](software/ZPLAN/) | 1 | 1 |
| [ZPLANplus](software/ZPLANplus/) | 5 | 5 |
| [breedSimulatR](software/breedSimulatR/) | 1 | 1 |
| [crossword](software/crossword/) | 1 | 1 |
| [genomicSimulation](software/genomicSimulation/) | 1 | 1 |
| [pSBVB](software/pSBVB/) | 1 | 1 |

Machine-readable indexes live in [`catalog/`](catalog/).

## Layout

```text
software/<Software>/<AuthorYear>/
  README.md
  caseNN_<question_slug>/
    breedsimbench.json          # canonical IDs for this repository
    case_manifest.json
    case_overview.md
    model_input/                # closed-book prompt, context, figure(s), task JSON
    literature_reference/       # published answers and provenance (public)
    source/                     # paper.url and source_manifest.md only
```

Canonical case ID: `Software.AuthorYear.caseNN_slug`  
Example: `AlphaSimR.Coelho2024.case01_conv_parent_replacement_rate`

Unsplit publications are stored as a single `case01_<topic>` directory so later atomic splits can add `case02` without moving the study.

## Case contract

1. One case encodes one scientific decision variable. Repeated conditioning factors (heritability, G×E, horizon) are evaluation scenarios, not extra cases.
2. `model_input/` must not reveal the winner, ranking, or numeric published outcome.
3. `literature_reference/` holds the public answer key: `candidate_results.csv`, `reference_summary.md`, `result_sources.md`, and `important_discussion.txt`.
4. Source papers are cited by DOI. Publisher PDFs and author code dumps are not stored here; follow `source/paper.url` and `source/source_manifest.md`.
5. Lin et al. (2016) used the AlphaSim predecessor and is filed under `software/AlphaSimR/Lin2016`.

## Using the benchmark

Closed-book input for a case is everything under `model_input/`. Score against `literature_reference/candidate_results.csv` and the accompanying provenance notes. Do not treat `ai4b_v4_grade` in the catalog as a scientific quality label; it only records whether one downstream agent stack could execute the case.

## Provenance

Cases were curated from peer-reviewed breeding-simulation papers and assembled from four internal collections:

| Collection | Role in this release |
|---|---|
| AlphaSimR atomic cases | Preferred source when a paper was split into one-decision cases |
| Table 1 v1 (Bančič et al. 2025 AlphaSimR review) | Adds Batista 2021, Werner 2023, and Table 1 metadata |
| more_real_cases v1 | Non-AlphaSimR software families |
| more_real_cases v2 | Additional software families not already represented |

Duplicate publications were collapsed onto the most split, answer-complete package.

## License

Curated prompts, manifests, and catalog files are released under [CC BY 4.0](LICENSE). Figures excerpted for the task, paper text, and any linked source code remain under their original publisher or author licenses. Do not treat a DOI link as permission to republish a PDF.

## Citation

See [`CITATION.cff`](CITATION.cff). Please also cite the original simulation paper named in each case's `source/paper.url`.
