# Module: `aggregate`

Merges the results from [annotate](Module-annotate) and [de-novo](Module-de-novo) into a single report. The functional classifications and viral-origin confidence from `annotate` are combined with the annotation-independent AVG/viral predictions from `de-novo`, so AVGs supported by either approach (or both) appear in one table.

This module is run automatically as the final step of [end-to-end](Module-end-to-end). Run it directly when you have produced `annotate` and `de-novo` outputs separately.

## Basic usage

```bash
checkamg aggregate \
  -a /path/to/annotate_output \
  -d /path/to/denovo_output \
  -o /path/to/aggregate_output
```

## Parameters

### Input directories

| Argument | Description |
| --- | --- |
| `-a`, `--annotate-dir` | Path to the CheckAMG `annotate` output directory (required). |
| `-d`, `--denovo-dir` | Path to the CheckAMG `de-novo` output directory (required). |

### Outputs

| Argument | Default | Description |
| --- | --- | --- |
| `-o`, `--output` | required | Output directory for the aggregated results. |
| `-pq`, `--save-to-parquet` / `--no-...` | off | Write the final aggregated results as parquet instead of TSV (smaller, not human-readable without tools). Recommended for large datasets. |

### Resources

| Argument | Default | Description |
| --- | --- | --- |
| `-t`, `--threads` | 25% of available | Maximum number of threads. |
| `-m`, `--mem` | 80% of available | Memory limit in GB. |
| `--debug` / `--no-debug` | off | Enable debug-level logging. |

## Outputs

The output directory contains a `README.txt`, two main tables, and a `detailed/` folder (tables as TSV, or parquet with `--save-to-parquet`), plus `CheckAMG_aggregate.log`, `config_aggregate.yaml`, and a `snakemake/` directory.

* `README.txt`: a summary of the run and a guide to every output file and column. Start here.
* `avg_predictions.tsv`: the main result, with one row per AVG supported by `annotate`, `de-novo`, or both. The "Evidence Class" column records which:
  * `annotate and de-novo`: `annotate` classifies the protein as an AVG with high or medium viral-origin confidence, and `de-novo` assigns a final AVG confidence of medium or higher.
  * `annotate only`: supported by `annotate` but not by `de-novo`.
  * `de-novo only`: supported by `de-novo` but not by `annotate`. This includes proteins that `annotate` classified as AVGs at low viral-origin confidence, and proteins with no `annotate` AVG type, which annotation-based prediction alone would miss.

  `Final AVG Probability`/`Final AVG Confidence Level` come from `de-novo` and are the combined probability/confidence that a protein is both auxiliary-like AND viral. When available, use this confidence level to judge AVG predictions. `Viral Origin Confidence (annotate)` is the `annotate` LightGBM viral-origin call. `AVG Type`, `Function`, the AMG weight, the functional categories, the supporting HMM hit, and the "Protein in Strict Viral Region" column come from `annotate` (see [annotate outputs](Module-annotate#outputs)).
* `genome_summary.tsv`: one row per genome, with AVG counts by final AVG confidence, AVG type, and evidence class.
* `detailed/`:
  * `all_proteins.tsv`: one row per protein from the joined `annotate` and `de-novo` results (proteins present in only one module are retained), including proteins not supported as AVGs (Evidence Class `not supported`). Proteins with no mapped category are filled with `Unknown` when they have no `annotate` function (e.g. de-novo-only proteins) and `Other` when they are `unclassified` with no category.
  * `aggregated_results_detailed.tsv`: the same rows but keeping both modules' predictions side by side. It has separate `Viral Probability (annotate)` / `Viral Confidence Level (annotate)` (the `annotate` LightGBM viral-origin call) and `Viral Probability (de-novo)` / `Viral Confidence Level (de-novo)` columns, alongside `Classification (annotate)`, `Function (annotate)`, and the de-novo `AVG-like *` and `Final AVG *` columns.
  * `run_summary.tsv`: the number of proteins, the confidence levels that count as support from each module, and the number of AVGs in each evidence class and at each final AVG confidence level.

A single AVG (especially an AMG) can list multiple functional categories because its matched reference family has been described in multiple pathways, and this does **not** mean the gene acts in all of them (or any). See [Why does one AVG have multiple function categories?](FAQ#multiple-categories).

`aggregate` also accepts `annotate` outputs from CheckAMG versions before 1.2. In that case, the AMG weight and supporting HMM columns are left empty.
