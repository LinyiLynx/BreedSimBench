# Input sources — ADAM_Liu2019_resource_demo

All model-input content is drawn from the leak-free (design/setup) portions of:

> Liu H, Tessema BB, Jensen J, Cericola F, Andersen JR, Sørensen AC. *ADAM-Plant: A Software for
> Stochastic Simulations of Plant Breeding From Molecular to Phenotypic Level and From Simple
> Selection to Complex Speed Breeding Programs.* Front. Plant Sci. 2019;9:1926.
> doi:10.3389/fpls.2018.01926. (Open access, CC BY 4.0.)

This is the ADAM-Plant software paper. The model input is built only from its **worked breeding
example** — a three-plan comparison (phenotypic selection vs genomic selection vs speed breeding)
in a commercial wheat program — using only the design/setup portions of that example.

## Provenance of each model-input element

| Model-input element | Source location in paper |
|---|---|
| Decision: three plans (PS / GS / speed breeding with GS) | Abstract; "An Example of Using ADAM-Plant" (case study) |
| GS from F5 after a 10-year phenotypic burn-in (years 11-25) | Case study (breeding-scheme description) |
| Speed breeding compresses F1-F4 into one year | Case study; speed-breeding-structure figure |
| Secondary factor: YP-YA genetic correlation {0.1,0.3,0.5,0.7}; BVP-yield fixed 0 | Case study (scenarios / correlation levels) |
| Traits BVP / YP / YA and heritabilities 0.1 / 0.2 / 0.3 | Case study (trait definitions); h2 from Cericola et al. 2017 |
| Founder genome: 988 realized wheat genomes, 9582 loci, 1039 QTL, 8543 markers | Case study ("Genome and Founder Population") |
| Breeding cycle F1->F8 with per-stage line numbers (225->75->30->5) | Case study; program-structure and one-cycle figures |
| Primary metric: rate of genetic gain for YA over generations 11-25, 60 replicates | Case study ("Comparison of breeding plans") |
| Secondary metric: additive genetic variance for YA at generation 25 | Case study (variance results context; metric definition only) |
| GxE modelled by treating YP (F5) and YA (F6/F7) as distinct correlated traits | Case study (trait/GxE description) |
| Simulation engine ADAM-Plant | Whole paper (this is the software description) |

## Input images

`model_input/input_images/` contains four figures that depict ONLY the program design and contain
NO results:

- `figure_01_program_structure_parallel_cycles.png` — source **Figure 2**: the program structure
  with parallel/overlapping annual cycles over the 25-year horizon. Design structure only.
- `figure_02_speedbreeding_structure.png` — source **Figure 3**: the speed-breeding program
  structure, showing how generations F1-F4 are compressed within a single year. Design only.
- `figure_03_cycle_phenotypic_selection.png` — source **Figure 4**: one breeding cycle under
  phenotypic selection, showing per-stage line numbers and the trials (BVP/YP/YA) at each stage.
  The per-stage selected counts are selection intensities (design structure), not results.
- `figure_04_cycle_genomic_selection.png` — source **Figure 6**: one breeding cycle under genomic
  selection, showing where GEBV-based selection replaces phenotypic selection (from F5). Design
  structure only; no genetic-gain or variance values.

Source **Figure 1** (the ADAM-Plant software architecture / data-flow diagram) is deliberately
**not** included: it documents the generic software pipeline, not the design of this specific
breeding program, and is not needed to specify the simulation task.

These four images are legitimate model-input material because they describe the program the model
must simulate, not any outcome of the comparison.

## Leak-avoidance confirmation

The following categories exist in the source and were **deliberately excluded** from the model
input because they reveal the answer; they are retained only in the reviewer-only package
(`literature_reference/`):

- **Rate-of-genetic-gain values** for PS, GS, and speed breeding at each correlation level
  (source Table 1).
- **The magnitude of the GS-versus-PS improvement and the incremental speed-breeding improvement**
  (the headline effect-size statements from the abstract and results).
- **End-of-program genetic-variance values** for each plan (source Table 1) and which plan retains
  the most variance.
- **All results figures** (source Figures 5, 7, 8 — average YA breeding value over time) and the
  authors' conclusion.

Only the task framing, the three candidate plans, the trait/architecture parameters, the program
structure (incl. the four design schematics), the simulation protocol, and the metric *definitions*
appear in the model input. No numeric result, ranking, or recommendation sentence from the source
is present in any model-input file.
