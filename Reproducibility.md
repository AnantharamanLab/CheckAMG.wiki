# Reproducibility

CheckAMG ships with curated reference tables and pre-built databases. The notebooks in [`notebooks/`](https://github.com/AnantharamanLab/CheckAMG/tree/main/notebooks) build those resources, train and evaluate the models behind CheckAMG, run the benchmarks and the soil and human-gut application, and produce the figures and tables in the manuscript. They are **not required to run CheckAMG**.

## What the notebooks reproduce

Jupyter notebooks compute results and write tables to `notebooks/tables/<analysis>/`. R Markdown files read those tables and write figures to `notebooks/plots/<analysis>/` and figure source data to `notebooks/tables/<analysis>/source_data/`. Rendering an R Markdown file reproduces its figures from the tables in the repository, and re-running an analysis notebook reproduces its tables from its inputs.

The notebooks contain the code for every step, but the most expensive steps need days of compute, GPUs, or databases of hundreds of gigabytes. Their outputs are cached outside the repository, and a notebook reads a cached output instead of recomputing it. These steps are:

* HMM annotation and the database builds: the `annotate` database `CheckAMG_annotate_db_v1.1_20260316` and the `de-novo` database `CheckAMG_denovo_db_v1.1_20260714`.
* Protein embedding with ESM-2 (`esm2_t30_150M`) and finetuning of CheckAMG-PST from PST-TL-P__large on GPUs.
* The LightGBM hyperparameter search.
* The benchmark runs of CheckAMG, DRAM-v v1.5.0, VIBRANT v1.2.1, VirSorter2 v2.2, and geNomad v1.11.0, through Snakemake v7.32.4 workflows in `notebooks/accessory_scripts/`.
* The CheckAMG runs on the MetaVR soil and human-gut genomes.
* In `functional_propagation.ipynb`, the FAISS neighbor searches and the MMseqs2 alignments (MMseqs2 14.7e284) and clusterings (MMseqs2 18.8cc5c).
* In `novel_avgs.ipynb`, the Foldseek (10.941cd33) searches in ProstT5 mode against PDB100, BFVD, and AFDB50.

The large inputs and intermediate datasets are available as the Supplemental Data on Zenodo ([DOI 10.5281/zenodo.22904215](https://doi.org/10.5281/zenodo.22904215)).

The notebooks read and write absolute paths on the analysis server. The paths are set in the first code cells of each notebook.

The cached CheckAMG runs were produced with versions before 1.2, which reorganized the output files (see the [changelog](https://github.com/AnantharamanLab/CheckAMG/blob/main/changelog.md)). The notebooks therefore read the earlier file names and locations, such as `results/final_results.tsv`. CheckAMG 1.2 and later produce the same predictions under the new names (e.g. `results/detailed/all_proteins.tsv`).

Four cached results came from runs that were not deterministic:

* the Leiden protein families in `novel_avgs.ipynb`
* the UMAP embedding, its HDBSCAN clusters, and the embedding-neighbor fractions in `soil_gut_avgs.ipynb`
* the choice among equally frequent labels in `functional_propagation.ipynb`
* the subsample plotted in Extended Data Figure 7C by `dramv_pfam_analysis_figures.Rmd`

The code now fixes the seeds, thread order, and tie-breaks. A rebuild from scratch is deterministic, but it can differ from these cached results.

## Environment

The CheckAMG package environment is defined in `environment.yaml`, `requirements.txt`, and `pyproject.toml`. The notebooks have no environment file in the repository. They ran in two conda environments and one R installation, with these versions:

| environment | used by | versions |
| --- | --- | --- |
| Python 3.10.11 | all notebooks not listed in the next row | polars 1.31.0, pandas 2.3.3, numpy 1.26.4, scipy 1.15.3, scikit-learn 1.7.2, lightgbm 4.6.0, statsmodels 0.14.0, faiss 1.12.0, pytables 3.10.1, duckdb 1.2.2, pyhmmer 0.10.13, pyarrow 13.0.0 |
| Python 3.11.3 | `esm_embed_data`, `pst_embed_data`, `train_pst`, `eval_pst`, `build_denovo_db`, `novel_avgs`, `soil_gut_avgs` | polars 1.42.1, pandas 3.0.3, numpy 2.4.6, scipy 1.17.1, scikit-learn 1.8.0, torch 2.10.0, faiss 1.13.2, pytables 3.11.1, igraph 1.0.0, umap-learn 0.5.12, pyhmmer 0.12.1, ptn-set-transformer 2.8.0 |
| R 4.3.3 | all R Markdown files | tidyverse 2.0.0, ggplot2 3.5.2, dplyr 1.1.4, arrow 13.0.0, patchwork 1.3.2, cowplot 1.1.3, eulerr 7.0.0, ComplexUpset 1.3.3, ggrepel 0.9.8, scales 1.4.0, data.table 1.17.0, rmarkdown 2.29 |

External tools, beyond the benchmark tools above: MMseqs2 14.7e284 and 18.8cc5c, Foldseek 10.941cd33 with the ProstT5 weights, and the DefenseFinder models v3.1.0.

## Notebooks and R Markdown files, in run order

Each file depends only on files above it. [`notebooks/README.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/README.md) gives the same order.

| step | file | purpose, inputs, and outputs |
| --- | --- | --- |
| 1 | [`make_checkamg_required_tables.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/make_checkamg_required_tables.ipynb) | Builds the curated tables in `CheckAMG/files/` from upstream databases: the HMM id to name map, the AMG, APG, and AReG tables with AMG weights, the filter tables, the functional categories, and the viral hallmark and mobile gene lists. |
| 2 | [`build_annotate_db.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/build_annotate_db.ipynb) | Downloads and formats the KEGG, FOAM, Pfam, PHROGs, dbCAN, METABOLIC, and CAMPER HMMs into the `annotate` database, with database-provided cutoffs. |
| 3 | [`train_test_datasets.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/train_test_datasets.ipynb) | Assembles the labeled viral, MGE, and host protein datasets from geNomad and proGenomes genomes and runs `annotate` on them. |
| 4 | [`train_test_split.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/train_test_split.ipynb) | Splits the datasets into training, validation, and ten test sets by genome cluster, using an all-against-all MMseqs2 alignment and `accessory_scripts/compute_aai_self.py` and `train_test_split.py`. Writes Supplemental Data 1 and 2 and `tables/lgbm/train_test_dataset_composition.tsv`. |
| 5 | [`train_lgbm.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/train_lgbm.ipynb) | Trains and calibrates the LightGBM viral-origin model used by `annotate` with `accessory_scripts/train_eval_lgbm.py`. Writes the `lgbm_*.joblib` assets in `CheckAMG/files/` and the evaluation tables in `tables/lgbm/`. |
| 6 | [`lgbm_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/lgbm_figures.md) | Extended Data Figures 2 and 3 from `tables/lgbm/`. |
| 7 | [`esm_embed_data.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/esm_embed_data.ipynb) | Writes the training and test protein FASTA and parquet files and computes their ESM-2 embeddings. |
| 8 | [`pst_embed_data.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/pst_embed_data.ipynb) | Converts the ESM-2 embeddings into graph-formatted PST inputs, which with the step 7 files form Supplemental Data 5. |
| 9 | [`train_pst.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/train_pst.ipynb) | Finetunes CheckAMG-PST with [`checkamg train`](Module-train) and predicts the test sets. The released checkpoint is Supplemental Data 6. |
| 10 | [`eval_pst.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/eval_pst.ipynb) | Evaluates CheckAMG-PST on each test set and derives the `de-novo` thresholds in `CheckAMG/files/pst_thresholds.json`. Writes `tables/pst/`. |
| 11 | [`pst_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/pst_figures.md) | Figure 4 from `tables/pst/`. |
| 12 | [`build_denovo_db.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/build_denovo_db.ipynb) | Packages the `de-novo` database: the CheckAMG-PST checkpoint, the training protein embeddings, their FAISS index, and labels. |
| 13 | [`compare_pst_lgbm.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/compare_pst_lgbm.ipynb) | Compares the CheckAMG-PST and LightGBM viral-origin probabilities and calls on the same test proteins. Writes `tables/compare_pst_lgbm/`. |
| 14 | [`compare_pst_lgbm_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/compare_pst_lgbm_figures.md) | Extended Data Figure 8 from `tables/compare_pst_lgbm/`. |
| 15 | [`strict_viral_regions.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/strict_viral_regions.ipynb) | Collects annotation and genome context for example genomes that show the strict viral region calls. Writes `tables/genome_viz/`. |
| 16 | [`strict_viral_regions_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/strict_viral_regions_figures.md) | Extended Data Figure 1 from `tables/genome_viz/`. |
| 17 | [`amg_benchmark_predictions.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_benchmark_predictions.ipynb) | Runs CheckAMG, DRAM-v, VIBRANT, VirSorter2, and geNomad on the benchmark datasets through the Snakemake workflows in `accessory_scripts/`. |
| 18 | [`amg_benchmark_data.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_benchmark_data.ipynb) | Compiles the tool outputs into per-gene prediction tables, Supplemental Data 3. |
| 19 | [`amg_annotations.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_annotations.ipynb) | Compiles every functional annotation of the benchmark genes, Supplemental Data 4. |
| 20 | [`dramv_pfam_analysis.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/dramv_pfam_analysis.ipynb) | Compares per-gene Pfam hit counts from DRAM-v, CheckAMG, and HMMER on the benchmark genes against the same Pfam release. Writes `tables/DRAMV_pfam/`. |
| 21 | [`dramv_pfam_analysis_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/dramv_pfam_analysis_figures.md) | Extended Data Figure 7 from `tables/DRAMV_pfam/`. |
| 22 | [`amg_benchmark_comparisons.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_benchmark_comparisons.ipynb) | Compares the AMG calls of CheckAMG, DRAM-v, and VIBRANT, their reference AMG sets, and the CheckAMG confidence tiers. Writes `tables/amg_benchmark/`. |
| 23 | [`amg_benchmark_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_benchmark_figures.md) | Figure 3 and Extended Data Figures 4, 5, and 6 from `tables/amg_benchmark/`. |
| 24 | [`amg_reference_weights_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/amg_reference_weights_figures.md) | Figure 2 from `CheckAMG/files/AMGs.tsv`. |
| 25 | [`run_pipeline.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/run_pipeline.ipynb) | Runs CheckAMG `annotate`, `de-novo`, and `aggregate` on the MetaVR soil and human-gut genomes. |
| 26 | [`functional_propagation.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/functional_propagation.ipynb) | Section 0.1 builds and caches the neighbor searches, query sets, sequence identities, and MMseqs2 clusterings that this notebook and `novel_avgs.ipynb` read. The notebook then calibrates two-tier functional label propagation on held-out proteins, applies it to the soil and human-gut AVGs, scans the sequence-similarity invisible AVGs with DefenseFinder, and compares sequence clustering with embedding transfer. Writes `tables/propagation/`. |
| 27 | [`novel_avgs.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/novel_avgs.ipynb) | Searches the sequence-similarity invisible AVGs with Foldseek, groups them into Leiden families in the CheckAMG-PST embedding, and compares CheckAMG-PST with its frozen ESM-2 backbone. Writes `tables/novel_avgs/`. |
| 28 | [`soil_gut_avgs.ipynb`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/soil_gut_avgs.ipynb) | Builds the per-protein table of soil and human-gut AVGs, their embedding UMAP and clusters, and the inputs of the enrichment tests. Writes `tables/soil_gut_avgs/`. |
| 29 | [`functional_propagation_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/functional_propagation_figures.md) | Extended Data Figure 9 and `tables/propagation/propagation_evaluation.csv` from `tables/propagation/` and `tables/novel_avgs/`. |
| 30 | [`soil_gut_avgs_figures.md`](https://github.com/AnantharamanLab/CheckAMG/blob/main/notebooks/soil_gut_avgs_figures.md) | Figures 5 and 6, Extended Data Figure 10, and the enrichment tests behind Supplemental Table 14, from `tables/soil_gut_avgs/`, `tables/propagation/`, and `tables/novel_avgs/`. |

## Figures, tables, and data in the manuscript

Paths are relative to `notebooks/` unless they start with `CheckAMG/`. The supplemental tables and source-data workbooks are these files converted to Excel with a title row, outside the notebooks. Any other step done outside the notebooks is stated in its row.

### Figures

| item | produced by | saved output |
| --- | --- | --- |
| Figure 1 | drawn outside the notebooks | workflow schematic |
| Figure 2 | `amg_reference_weights_figures.Rmd` | `plots/amg_benchmark/reference_weight_ratio_vl_composite.png`. Source data: `CheckAMG/files/AMGs.tsv` |
| Figure 3 | `amg_benchmark_figures.Rmd` | `plots/amg_benchmark/amg_comparisons_composite.png`, `tables/amg_benchmark/source_data/fig3*.csv` |
| Figure 4 | `pst_figures.Rmd` | `plots/pst/pst_composite.png`. Source data assembled outside the notebooks from `tables/pst/pst_roc_points.parquet`, `pst_pr_points.parquet`, and `pst_reliability_points.parquet` |
| Figure 5 | `soil_gut_avgs_figures.Rmd` | `plots/soil_gut_avgs/soil_gut_avgs_summary.png`, `tables/soil_gut_avgs/source_data/fig5*.csv`. The per-protein label sheet of panel D was assembled outside the notebooks from `tables/novel_avgs/novel_master_per_protein.parquet` and `tables/novel_avgs/structural_match_winner_per_protein.parquet` |
| Figure 6 | `soil_gut_avgs_figures.Rmd` | `plots/soil_gut_avgs/soil_gut_avgs_ecology.png`, `tables/soil_gut_avgs/source_data/fig6A_umap_biome_skew_points_part*.csv` (one table in four parts), `fig6A_umap_region_labels.csv`, `fig6B_biome_partition_plotted.csv` |
| Extended Data Figure 1 | `strict_viral_regions_figures.Rmd` | `plots/genome_viz/genome_maps_combined.png`. Source data assembled outside the notebooks from `tables/genome_viz/genes_feature_table.parquet` |
| Extended Data Figure 2 | `lgbm_figures.Rmd` | `plots/lgbm/lgbm_composite.png`. Source data: `tables/lgbm/train_test_dataset_composition.tsv` (A) and `tables/lgbm/lgbm_reliability_points.parquet` (D). Panels B and C were thinned outside the notebooks from `tables/lgbm/lgbm_roc_points.parquet` and `lgbm_pr_points.parquet` |
| Extended Data Figure 3 | `lgbm_figures.Rmd` | `plots/lgbm/lgbm_strict_viral_region_compare.png`, `tables/lgbm/lgbm_benchmark_summary_table_strict_strat.tsv` |
| Extended Data Figure 4 | `amg_benchmark_figures.Rmd` | `plots/amg_benchmark/amg_reference_sets_composite.png`, `tables/amg_benchmark/source_data/edfig4*.csv` |
| Extended Data Figure 5 | `amg_benchmark_figures.Rmd` | `plots/amg_benchmark/amg_all_tiers_composite.png`, `tables/amg_benchmark/source_data/edfig5*.csv` |
| Extended Data Figure 6 | `amg_benchmark_figures.Rmd` | `plots/amg_benchmark/amg_nonoverlap_composite.png`, `tables/amg_benchmark/source_data/edfig6*.csv` |
| Extended Data Figure 7 | `dramv_pfam_analysis_figures.Rmd` | `plots/DRAMV_pfam/dramv_pfam_composite.png`. Source data: `tables/DRAMV_pfam/dramv_pfam_ecdf_points.tsv` (A), `dramv_pfam_clans_per_gene.tsv` (B), a subsample of `dramv_pfam_scatter.parquet` (C), `dramv_pfam_amg_calls.parquet` (D and E), and `dramv_pfam_support_by_pfam.tsv` (F) |
| Extended Data Figure 8 | `compare_pst_lgbm_figures.Rmd` | `plots/compare_pst_lgbm/compare_pst_lgbm_composite.png`. Source data: `tables/compare_pst_lgbm/task1_prob_2d_bins_fine.tsv` (A) and the other `task*.tsv` tables |
| Extended Data Figure 9 | `functional_propagation_figures.Rmd` | `plots/functional_propagation/functional_propagation_supplement.png`, `tables/propagation/source_data/edfig9[A-I]_*.csv` |
| Extended Data Figure 10 | `soil_gut_avgs_figures.Rmd` | `plots/soil_gut_avgs/within_biome_amg_by_host.png`, `tables/soil_gut_avgs/AVG_L2_function_host_enrichment.csv` |
| Supplemental Figure 1 | drawn outside the notebooks | `annotate` workflow schematic |
| Supplemental Figure 2 | drawn outside the notebooks | `de-novo` workflow schematic |

### Supplemental tables

| table | produced by | saved output |
| --- | --- | --- |
| 1 | `train_lgbm.ipynb` | `tables/lgbm/lgbm_feature_importance.tsv` |
| 2 | `train_lgbm.ipynb` | `tables/lgbm/lgbm_benchmark_summary_table_strict_strat.tsv` |
| 3 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/AMGs.tsv` |
| 4 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/APGs.tsv` |
| 5 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/AReGs.tsv` |
| 6 | assembled outside the notebooks from the APG and AReG keyword lists defined in `make_checkamg_required_tables.ipynb` | none |
| 7 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/AMG_filters.tsv`, `APG_filters.tsv`, and `AReG_filters.tsv`. A type column was added outside the notebooks |
| 8 | `amg_benchmark_comparisons.ipynb` | `tables/amg_benchmark/AMG_annotations_categorized.tsv` |
| 9 | `amg_benchmark_comparisons.ipynb` | `tables/amg_benchmark/AMG_default_high_members.tsv` |
| 10 | `soil_gut_avgs.ipynb` | `tables/soil_gut_avgs/avg_master_per_protein.parquet` |
| 11 | `functional_propagation.ipynb`, Section 16 | `tables/propagation/clustering_vs_embedding_comparison.csv` |
| 12 | `functional_propagation.ipynb`, Section 16 | `tables/propagation/clustering_vs_embedding_coverage_matched.csv` |
| 13 | assembled outside the notebooks from `tables/novel_avgs/structural_match_winner_per_protein.parquet` (`novel_avgs.ipynb`) | none |
| 14 | `soil_gut_avgs_figures.Rmd` | `tables/soil_gut_avgs/AVG_L1_L2_function_biome_enrichment_combined.csv` |
| 15 | assembled outside the notebooks from the excluded KEGG BRITE categories defined in `make_checkamg_required_tables.ipynb` | none |
| 16 | assembled outside the notebooks from the filter keywords defined in `make_checkamg_required_tables.ipynb` | none |
| 17 | assembled outside the notebooks from the GO subtrees defined in `make_checkamg_required_tables.ipynb` | none |
| 18 | assembled outside the notebooks from the metabolic-ratio intermediates of `make_checkamg_required_tables.ipynb` | none |
| 19 | assembled outside the notebooks from the transporter substrate classes defined in `make_checkamg_required_tables.ipynb` | none |
| 20 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/mobile_genes.tsv` |
| 21 | `dramv_pfam_analysis.ipynb` | `tables/DRAMV_pfam/dramv_pfam_hits_clans_summary.tsv` |
| 22 | `eval_pst.ipynb` | `tables/pst/pst_threshold_points.tsv`. The AUPRC, AUROC, and threshold columns were joined outside the notebooks from `tables/pst/pst_auc_summary.tsv` and `pst_thresholds.tsv` |
| 23 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/AMGs_categorized.tsv` |
| 24 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/APGs_categorized.tsv` |
| 25 | `make_checkamg_required_tables.ipynb` | `CheckAMG/files/AReGs_categorized.tsv` |
| 26 | `functional_propagation_figures.Rmd` | `tables/propagation/propagation_evaluation.csv` |
| 27 | `functional_propagation.ipynb`, Section 16 | `tables/propagation/leave_cluster_out_stress_test.csv` |

### Supplemental Data

The Supplemental Data files are on Zenodo ([DOI 10.5281/zenodo.22904215](https://doi.org/10.5281/zenodo.22904215)).

| file | produced by | content |
| --- | --- | --- |
| Supplemental Data 1 | `train_test_split.ipynb` | training and test protein FASTA files |
| Supplemental Data 2 | `train_test_split.ipynb` | training and test splits as parquet tables |
| Supplemental Data 3 | `amg_benchmark_data.ipynb` | raw CheckAMG, DRAM-v, and VIBRANT benchmark results |
| Supplemental Data 4 | `amg_annotations.ipynb` | all functional annotations of the benchmark genes |
| Supplemental Data 5 | `esm_embed_data.ipynb`, `pst_embed_data.ipynb`, `train_pst.ipynb` | CheckAMG-PST training and test proteins, and their graph-formatted inputs |
| Supplemental Data 6 | `train_pst.ipynb`, packaged by `build_denovo_db.ipynb` | the released CheckAMG-PST checkpoint |
| Supplemental Data 7 | assembled outside the notebooks from the protein list in `tables/soil_gut_avgs/avg_master_per_protein.parquet` (`soil_gut_avgs.ipynb`) | sequences of the 541,199 soil and human-gut AVG proteins |
