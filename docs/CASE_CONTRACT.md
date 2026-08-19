# Case contract

Each BreedSimBench case is an independently scoreable breeding-simulation task derived from a published study.

## Directory

```text
software/<Software>/<AuthorYear>/caseNN_<slug>/
  breedsimbench.json
  case_manifest.json
  case_overview.md
  model_input/
  literature_reference/
  source/
```

## Rules

1. One scientific decision variable per case. Coupled components stay together when splitting them would change the published question.
2. Candidates differ only on that variable. Invariant conditions belong in `fixed_conditions`.
3. Conditioning axes such as heritability or G×E become `evaluation_scenarios` when they ask the same decision question.
4. `model_input/` is closed-book: no winner, ranking, or result value.
5. `literature_reference/` is the public answer key.
6. `source/` stores DOI links and a source manifest, not publisher PDFs.
7. Two publications that share an author-year (for example Sitzenstock 2013) use a topic suffix in the study folder: `Sitzenstock2013_horse_embryo`.
