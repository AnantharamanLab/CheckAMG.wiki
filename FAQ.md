# Frequently Asked Questions

## What is an AVG?

An AVG is an **A**uxiliary **V**iral **G**ene: a virus-encoded gene that is non-essential for viral replication but augments host metabolism (AMGs), physiology (APGs), or regulation (AReGs). Historically, many auxiliary genes were referred to broadly as AMGs, but the term AVG has been adopted to include broader host-modulating functions, not just metabolism (see [Martin et al. (2025) *Nat Microbiol*](https://doi.org/10.1038/s41564-025-02095-4)).

Examples:

* A virus-encoded *psbA* or *soxY* is an AMG because they encode proteins with functions in host photosynthesis and sulfide oxidation.
* A virus-encoded VasG type VI secretion system protein or HicA toxin is an APG because they are involved in host physiology.
* A LuxR transcriptional regulator or an AsiA anti-sigma factor protein is an AReG because they are likely involved in the regulation of host gene expression.

Despite the name "CheckAMG", this tool predicts APGs and AReGs as well as AMGs, differing only by functional annotation criteria.

## How does CheckAMG predict AVGs overall?

CheckAMG offers two independent approaches:

* **[annotate](Module-annotate)** (annotation-based): profile HMM searches assign functional annotations, curated reference lists and filters classify candidates as AMG/APG/AReG, and viral genome context assigns a viral-origin confidence.
* **[de-novo](Module-de-novo)** (annotation-independent): the PST genome language model embeds query proteins and a nearest-neighbor search against a labeled reference predicts whether each protein is virus-encoded and auxiliary, without using annotations.

The two can be combined with [aggregate](Module-aggregate) or run together via [end-to-end](Module-end-to-end). `de-novo` is more sensitive and can recover AVGs that `annotate` cannot detect, while `annotate` provides functional classification and curation. See the [Home](Home) page for guidance on which to run.

## <a name="which-files"></a>Which output files should I look at first?

> **TL;DR** Open `README.txt`, then `avg_predictions.tsv`.

Each results folder starts with a `README.txt` that summarizes the run and explains every file and column, and two main tables:

* `avg_predictions.tsv`: one row per predicted AVG.
* `genome_summary.tsv`: one row per genome, with AVG counts.

For `end-to-end` runs, start with `03_aggregate/avg_predictions.tsv`, which combines the `annotate` and `de-novo` predictions. The `annotate` results in `01_annotate/results/` list the annotation-based predictions at every viral-origin confidence level. All other tables are in `detailed/`, including `all_proteins.tsv` (every protein, AVG or not) and, for `annotate`, `filtered_candidates.tsv` (proteins removed during curation, with the reason). See the [annotate](Module-annotate#outputs), [aggregate](Module-aggregate#outputs), and [end-to-end](Module-end-to-end#outputs) pages for the full list.

## How does `annotate` classify and curate its predictions?

`annotate` applies a multi-stage process:

1. Use curated profile HMMs that represent [metabolic](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/AMGs.tsv), [physiological](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/APGs.tsv), and [regulatory](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/AReGs.tsv) genes to produce initial AVG candidates.
2. Filter metabolic gene predictions by their **AMG weight** (see below) and, optionally, curated extra keyword/substring filters to remove unlikely [AMGs](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/AMG_filters.tsv), [APGs](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/APG_filters.tsv), and [AReGs](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/AReG_filters.tsv), controlled by `--filter-presets`).
3. Use viral genome context to assign a viral-origin confidence and, optionally, to filter predictions outside strict viral regions or within AVG arrays (see below).

> *Unclassified* genes are those with annotations that don't meet thresholds for confident AVG classification, not necessarily unannotated genes.

## <a name="amg-weight"></a>What is the AMG weight?

The AMG weight (`--min-amg-weight`, default `0.6`) is a continuous score of 0.0-1.0 assigned to each metabolic annotation. It is a capped geometric mean of two components:

1. The ratio of auxiliary-like to non-auxiliary-like metabolic annotations for that function.
2. The function's rarity in viral genomes (its [VL-score](https://doi.org/10.1038/s41467-026-72028-0)).

Higher (more conservative) weights indicate functions that are predominantly associated with metabolic pathways and are uncommon in viral genomes broadly. Lower (more permissive) weights indicate functions that are either very common in viral genomes (suggesting a non-auxiliary role), predominantly associated with non-metabolic or essential pathways, or both. A candidate AMG is retained only if its annotation's AMG weight is at least `--min-amg-weight`. Lowering the threshold is more permissive but increases the need for manual curation.

The AMG weight is applied alongside, and independently of, the `--filter-presets` keyword filters.

## How do the `--filter-presets` work?

The presets control keyword-based filtering of functional annotations, separate from the AMG weight. The default enables four `allow_*` categories (`allow_glucan`, `allow_nucleotide`, `allow_methyl`, `allow_lipid`), meaning glycosyl, nucleotide, methyl, and lipid annotations are kept and CheckAMG relies on the AMG weight plus essential-function filters to remove unlikely AVGs.

* `all_filters`: apply filtering in all four categories (strict; cannot be combined with other presets).
* `no_filter`: disable all filtering, including essential viral annotation filters (**not recommended**).

Use the default for most cases. Switch to `all_filters` to be stricter, or pass a custom comma-separated subset (e.g. `allow_glucan,allow_nucleotide`) to keep only specific categories. If you deviate from the default or lower `--min-amg-weight`, additional manual curation is recommended. See [annotate](Module-annotate#filter-presets) for the full list.

## <a name="multiple-categories"></a>Why does one AVG have multiple function categories?

CheckAMG reports multi-level functional categories (levels 1, 2, and 3) for classified AVGs, and a single AVG, particularly an AMG, can be assigned to **more than one** category. This is expected and reflects how the reference data are built, not a claim about the gene's actual activity.

In `avg_predictions.tsv`, the "Functional Category Paths (L1 > L2 > L3)" column lists every assignment as a full path (e.g. `Carbohydrate metabolism > Glycolysis / EMP; Energy metabolism > Glycolysis / EMP`), and the "Functional Categories (Level 1)" column lists the level 1 categories alone for filtering. The `*_gene_categories.tsv` tables in `detailed/` list one assignment per row.

The reference metabolic protein families that CheckAMG matches against have been described in the literature as participating in multiple metabolic pathways. When a query protein matches such a family, CheckAMG reports **all** of the pathways that family has been associated with, because, with sequence data alone and no host context, there is no way to determine which one (if any) the protein actually functions in.

Crucially, multiple reported categories do **not** mean the AVG is involved in all of those pathways. The gene may function in only one of them, or in none of them. The categories are a list of *potential* pathways the protein might be involved in, given only its sequence-based annotation. Confirming a genuine functional role requires evidence beyond what CheckAMG provides, such as host genomic context, expression data, or biochemical validation. See [Downstream analyses](Downstream-analyses) for suggested follow-up steps.

## What do the *viral-origin confidence* assignments mean?

> **TL;DR** They reflect the likelihood that a gene is virus-encoded (vs host/MGE).

> **Applies to `annotate` only.** Viral-origin confidence, its high/medium/low levels, [strict viral regions](#strict-viral-regions), and [AVG arrays](#avg-arrays) are all features of the annotation- and V/VL-score-based `annotate` module, which uses human-readable contextual information. They are **not** used by `de-novo`, which derives its own separate confidence levels from PST embeddings and nearest-neighbor voting (see [de-novo](Module-de-novo#outputs)).

AVGs often resemble host genes and can result from contamination. `annotate` uses local genome context to assign **high**, **medium**, or **low** viral-origin confidence based on:

1. Proximity to virus-like or viral hallmark genes.
2. Proximity to transposases or other [non-viral mobilization genes](https://github.com/AnantharamanLab/CheckAMG/blob/main/CheckAMG/files/mobile_genes.tsv).
3. Local viral gene content, determined using [V- and VL-scores](https://github.com/AnantharamanLab/V-Score-Search) ([Zhou et al., 2025](https://doi.org/10.1038/s41467-026-72028-0)).

A LightGBM model, trained on real and simulated viral/non-viral data, makes these assignments. Confidence levels refer to viral origin, not the functional annotation.

> `de-novo` reports its own separate confidence levels (**very high**, **high**, **medium**, **low**) for AVG-like, viral, and combined Final AVG probabilities, derived from PST nearest-neighbor voting rather than the LightGBM context model. See [de-novo](Module-de-novo#outputs).

## <a name="confidence-levels"></a>Which confidence levels should I use?

> **TL;DR** When in doubt, use high, but medium can be included if your input is virus-enriched.

The precision and recall of each confidence level depend on the input dataset.

* **High-confidence**: high-confidence predictions can almost always be trusted (false-discovery rate < 0.05 in most cases). They are conservative to maintain integrity even when viral proteins are rare. **Recommended when viral proteins are relatively rare (mixed-community metagenomes) or the input composition is unknown.**
* **Medium-confidence**: significantly increases recovery of truly viral proteins. Maintains FDR < 0.1 in datasets with at least ~33% viral proteins, but FDR rises as inputs become increasingly non-viral. **Recommended together with high-confidence for viromes, confident predictions from virus prediction tools, and isolate or complete viral genomes.**
* **Low-confidence**: not recommended for any analysis. These proteins lack sufficient support for viral origin and may be encoded by host or other non-viral sequence.

> If you ran `de-novo` (for example, through `end-to-end`), use the `de-novo` Final AVG Confidence Level in the [aggregate](Module-aggregate#outputs) outputs to judge AVG predictions when it is available. The viral-origin confidence above applies to the `annotate` results.

## <a name="strict-viral-regions"></a>What are strict viral regions?

> Applies to `annotate` only (not `de-novo`).

A strict viral region is a stretch of a contig where CheckAMG annotate is extra confident that it's genuinely viral. Strict viral regions are identified from window-average VL-scores (`--min-window-avg-vlscore`) and then refined using per-gene V-scores (`--min-flank-vscore`), or viral hallmark genes if `--use-hallmark` is enabled (stricter, lower recall).

Every gene's membership is reported in the "Protein in Strict Viral Region" column of `avg_predictions.tsv` and `detailed/all_proteins.tsv`. The `--filter-ambig-regions` option (off by default) excludes any prediction that does not overlap a strict viral region. It is disabled by default because strict-region calls can be too conservative when the annotation rate is low but other viral-origin signals are strong. Enable it to be extra conservative.

## <a name="avg-arrays"></a>What are AVG arrays and why are they filtered?

> Applies to `annotate` only (not `de-novo`).

An AVG array is a contiguous run of predicted AVGs on a contig. Long runs of adjacent AVGs typically indicate a non-auxiliary function (e.g. a core viral operon or a misannotated region) rather than genuine individual auxiliary genes. By default (`--filter-avg-arrays`, on), CheckAMG excludes runs of `--avg-array-limit` (default 3) or more AVGs in a row. Disable with `--no-filter-avg-arrays`, or change the run-length cutoff with `--avg-array-limit`.

## How does CheckAMG assign functions to proteins?

> **TL;DR** Profile HMM searches with adaptive adjustment of database-provided thresholds.

1. **Homology searching**: CheckAMG uses `pyhmmer` for fast, reproducible HMM searches of user proteins against profile HMMs.
2. **Databases**: searches run against
   * [KEGG Orthology (KO)](https://www.genome.jp/kegg/ko.html) ([Kanehisa et al., 2016](https://doi.org/10.1093/nar/gkv1070))
   * [FOAM](https://osf.io/5ba2v/?view_only=) ([Prestat et al., 2014](https://doi.org/10.1093/nar/gku702))
   * [Pfam-A](http://pfam.xfam.org/) ([Mistry et al., 2021](https://doi.org/10.1093/nar/gkaa913))
   * [PHROGs](https://phrogs.lmge.uca.fr/) ([Terzian et al., 2021](https://doi.org/10.1093/nargab/lqab067))
   * [dbCAN CAZyme HMMs](https://bcb.unl.edu/dbCAN2/) ([Zheng et al., 2023](https://doi.org/10.1093/nar/gkad328))
   * [METABOLIC HMMs](https://github.com/AnantharamanLab/METABOLIC/tree/master) ([Zhou et al., 2022](https://doi.org/10.1186/s40168-021-01213-8))
   * [CAMPER](https://github.com/WrightonLabCSU/CAMPER/tree/main) ([McGivern et al., 2024](https://doi.org/10.1101/2023.09.24.559193))
3. **Initial E-value**: a permissive E-value cutoff of `0.01` is applied during `hmmsearch` to minimize hits missed due to chunking/memory differences when parallelizing, which preserves reproducibility.
4. **Coverage filter**: after hits are collected, CheckAMG enforces a minimum HMM-profile coverage **and** a minimum query-sequence coverage (default `0.4` for both, via `--cov-fraction`), so functional inferences are not drawn from tiny partial alignments.
5. **Database-specific thresholds**:
   * **Pfam**: sequence-level gathering threshold (GA); hits below GA are excluded.
   * **FOAM, KEGG, METABOLIC, CAMPER**: use database-defined bit score thresholds with a relaxed fallback heuristic (below). METABOLIC now uses database-derived bitscore cutoffs.
6. **Fallback heuristic (FOAM, KEGG, METABOLIC, CAMPER)**: KEGG-derived thresholds can be overly strict for environmental viruses. Inspired by Anvi'o's [`anvi-run-kegg-kofams`](https://anvio.org/help/7.1/programs/anvi-run-kegg-kofams/#how-does-it-work), a hit below the database-provided threshold is still retained if all four hold: bit score >= `--bitscore-fraction-heuristic` (default `0.5`) of the threshold; E-value < `1e-5`; query coverage >= `0.4`; HMM coverage >= `0.4`. A similar heuristic improves recovery without compromising too much on precision ([Kananen et al., 2025](https://doi.org/10.1093/bioadv/vbaf039)).
7. **Fallback filtering for databases without defined cutoffs (dbCAN, PHROGs)**: minimum query coverage `0.4`, minimum HMM coverage `0.4`, minimum bit score `60` (`--bitscore`), maximum E-value `1e-5` (`--evalue`).
8. **Consolidation and best-hit reporting**: each protein is searched against every database. Results feed two independent paths:
   * **Annotation path (strict)**: only hits passing all quality filters are kept. The single best hit per protein per database is reported (lowest E-value, then highest bitscore), plus one cross-database top-hit summary per protein (`top_hit_hmm_id`, `top_hit_description`, `top_hit_db`).
   * **Scoring path (relaxed)**: all hits at E-value <= `1e-5` are retained regardless of annotation quality, best per protein-database pair. Used exclusively for V/VL-score assignment for genomic context scoring, not for functional annotation.

   Full, unfiltered `hmmsearch` output is always generated internally and can be copied to the output with `--keep-full-hmm-results` (use `--save-to-parquet` for large inputs).

These defaults balance accuracy and recall and are based on benchmarking and community best practices. Thresholds are configurable via `--bitscore`, `--bitscore-fraction-heuristic`, `--evalue`, and `--cov-fraction`, but changing them is generally not recommended.

## Why didn't all of the viruses/scaffolds in my input end up in the results?

By default, `checkamg annotate` requires each scaffold to meet **both** of these criteria:

* A minimum scaffold length of **5 kb**
* At least **4 ORFs** encoded by the scaffold

For nucleotide inputs, `checkamg annotate` checks both the scaffold length and the number of ORFs predicted by `pyrodigal-GV`. For amino-acid inputs, only the number of ORFs is checked; scaffolds are inferred from sequence headers to determine the number of ORFs per scaffold.

If sequences from your input are missing from the results, try setting `-l 1000 -f 1` to reduce the minimum scaffold length to **1 kb** and the minimum number of ORFs to **1**.

`checkamg de-novo` has additional requirements:

* Each scaffold must contain at least **5 ORFs**, either predicted by `pyrodigal-GV` or provided by the user. This cannot be adjusted.
* Each scaffold can contain at most **2,048 ORFs**. Scaffolds exceeding this limit are split into fragments and proceed through the pipeline.
* Amino-acid sequences can contain at most **20,000 residues**. Longer sequences are dropped and do not proceed through the pipeline.

Running `checkamg end-to-end` enforces the same limits for the `annotate` and `de-novo` modules. The minimum scaffold length and minimum number of ORFs can also be adjusted for `end-to-end` using the same arguments as `checkamg annotate`, as noted above. However, this only affects the filters applied in the `annotate` module, not `de-novo`.

## Snakemake

CheckAMG modules are executed as [Snakemake](https://snakemake.readthedocs.io/en/stable/) pipelines. If a run is interrupted, it can resume from the last complete step as long as intermediate files exist.
