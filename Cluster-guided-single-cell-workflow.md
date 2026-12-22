# Cluster-guided single-cell workflow

`WDL/ctat-mutations-DV-cluster-guided.wdl` (new in 6.0.0). On Dockstore as
[ctat-mutations-DV-cluster-guided](https://dockstore.org/workflows/github.com/MethodsDev/ctat-mutations-DV/ctat-mutations-DV-cluster-guided:master?tab=info)
(from 6.1.2).

## Why

A variant carried by one cell population is diluted when all cells are pooled. If those cells
contribute a small share of the reads at a site, the variant falls below the caller's threshold
and is missed, even though it is plain to see within that population. Calling each cell cluster
separately avoids the dilution.

## What it does

1. **Full-sample arm.** Runs the standard ctat-mutations-DV workflow on the whole sample,
   including annotation, the cancer report and the single-cell variant report.
2. **Per-cluster arm.** Splits the BAM by cell cluster, and runs DeepVariant on each cluster with
   at least `min_cells_per_cluster` cells (default 25).
3. **Low-fraction scan.** Counts alleles in each cluster to catch variants present in too few
   reads for DeepVariant to report.
4. **Re-measurement.** Every site found by any arm is re-counted in every cluster, so absence is
   measured rather than assumed.
5. **Background test.** A beta-binomial model of sequencing and library errors is fitted from
   the sample's own background positions, and each cluster's alt count is tested against it.
6. **Annotation.** The union of sites goes through the standard annotation, and optionally a
   recurrence panel of normals.
7. **Joint VCF.** One VCF with the clusters as samples.

This workflow stops at detection and annotation. Deciding what a variant is (germline, somatic,
RNA editing, artefact) is left to downstream analysis of the joint VCF.

## Inputs

| input | |
|---|---|
| `bam` | aligned single-cell BAM with cell-barcode and UMI tags |
| `cell_clusters_info` | two tab-separated columns: cell barcode, cluster name. Barcodes must match the BAM's cell-barcode tag exactly. Cluster names go into file names and shell commands: use letters, digits, `_` or `-` (numbers alone are fine), and do not use `POOLED` |
| `cell_barcode_bam_tag` | default `CB` |
| `umi_bam_tag` | default `UB`; pass the tag your BAM actually uses, or every read counts as its own molecule |
| `is_long_reads` | default true |
| `min_cells_per_cluster` | default 25 |
| `alpha_level` | background-test significance cutoff, default 0.001 |
| `pon_vcf` | optional panel of normals, with its index in `pon_vcf_index`; not chosen automatically here. For Kinnex data use `ctat_mutation_lib/pon/ctat_dv_pon.sc_kinnex_10x.hg38.v3/recurrence_sites.vcf.gz`. Adds `PON_N` and `PON_N_LOWVAF`, filters nothing |
| `immune_loci_bed` | optional BED of HLA / MHC / IG / TR regions, written to `IMMUNE_LOCUS` |
| `normalize_memory_gb` | memory for coverage capping, default 32 |

The annotation resources are the same as for the main workflow.

## The joint VCF

Each cluster is a sample column, with these FORMAT fields:

| field | |
|---|---|
| `GT` | 0/1 where detected |
| `DP`, `AD`, `VAF` | molecule depth, ref/alt molecule counts, alt fraction |
| `CELLS`, `ACELLS` | cells covering the site; cells carrying the alt |
| `RDP` | read depth |
| `BBP` | background-test p-value |
| `DVF` | this cluster's DeepVariant FILTER at the site |

INFO adds `FOUND_IN` (which arm found the site), `CLUSTERS_PRESENT`, `N_PRESENT`,
`CLUSTERS_DV_PASS`, `POOLED_PASS`, `MEDIAN_VAF_PRESENT`, and the panel and region flags, as well as
the standard annotations.

## The background model

The beta-binomial background model is the method described for SComatic (Muyas et al., Nat
Biotechnol 2024; see [[Citations]]). The code in ctat-mutations-DV is our own implementation of
that method. It counts cells rather than molecules. With UMIs, each molecule is an independent copy
of one RNA molecule, but molecules from the same cell are not independent observations of a
mutation: a mutation is carried by a cell's genome, and a strongly expressing cell yields many alt
molecules from one genotype. Cell-level effects (allele-specific expression, a cell with high RNA
editing, doublets) also put the same alt on many molecules of one cell. At background positions
sequencing errors almost never repeat within a cell (1.00 alt molecule per alt-carrying cell,
against 3.58 at candidate sites), so a model fitted on background and applied to molecule counts
would treat within-cell repeats as independent evidence and overstate significance. Counting cells
measures what the test is meant to ask: how many cells carry the allele.

## Further reading

- [docs/CLUSTER_GUIDED_DESIGN.md](https://github.com/MethodsDev/ctat-mutations-DV/blob/master/docs/CLUSTER_GUIDED_DESIGN.md): design and implementation
- [docs/BETA_BINOMIAL_BACKGROUND_MODEL.md](https://github.com/MethodsDev/ctat-mutations-DV/blob/master/docs/BETA_BINOMIAL_BACKGROUND_MODEL.md): the background model in detail
