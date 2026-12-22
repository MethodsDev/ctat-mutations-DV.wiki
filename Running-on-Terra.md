# Running on Terra

A GRCh38 workflow with every resource preconfigured is on Dockstore:
[hg38_ctat-mutations-DV](https://dockstore.org/workflows/github.com/MethodsDev/ctat-mutations-DV/hg38_ctat-mutations-DV:master?tab=info).

Import it into your Terra workspace, then set:

- `sample_id`
- `fastq_left` (and `fastq_right` for paired reads), or `bam` and `bai` (`bai` is optional; without it
  the BAM is sorted and indexed first)
- `is_long_reads` for PacBio data
- `singlecell_mode`, `cell_barcode_bam_tag` and `umi_bam_tag` for single-cell data
- `pon = "none"` for long reads that are not PacBio Kinnex; otherwise the matching panel of normals is
  chosen for you (see [[Variant annotation]])

The genome lib and annotation resources, including the OpenCRAVAT module library
(`cravat_v3.tar.gz`) and AlphaMissense, are read from the CTAT genome lib bucket. The annotation
switches (`incl_cravat`, `incl_alphamissense`, and so on) work as described in
[[Variant annotation]].

GPU DeepVariant is available with `deepvariant_use_gpu=true`.

Coverage capping runs with 32 GB of memory; raise `normalize_memory_gb` if that step runs out.

The [[Cluster-guided single-cell workflow]] is on Dockstore too, as
[ctat-mutations-DV-cluster-guided](https://dockstore.org/workflows/github.com/MethodsDev/ctat-mutations-DV/ctat-mutations-DV-cluster-guided:master?tab=info).
It takes its genome and annotation files as explicit inputs.

## Cost

Tasks run on preemptible VMs by default (`preemptible = 2`): each task tries up to two preemptible
VMs, which cost much less, before falling back to a regular VM. Set `preemptible = 0` to use
regular VMs throughout, for example when a deadline matters more than cost.
