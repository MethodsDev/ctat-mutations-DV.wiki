# Running ctat-mutations-DV

The `ctat-mutations-DV` script runs the whole pipeline. It reads the CTAT genome lib from
`--genome_lib_dir`, or from the `CTAT_GENOME_LIB` environment variable.

## Illumina paired-end reads

```bash
./ctat-mutations-DV \
    --left reads_R1.fastq.gz \
    --right reads_R2.fastq.gz \
    --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
    --sample_id my_sample \
    -O my_sample_out \
    --cpu 16
```

For single-end reads, give `--left` only.

## An existing alignment

```bash
./ctat-mutations-DV \
    --bam aligned.bam \
    --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
    --sample_id my_sample \
    -O my_sample_out
```

Add `--variant_ready_bam` if the BAM has already been through preprocessing (read groups,
duplicate marking and split-N-cigar handling); calling then starts straight away.

## PacBio long reads

```bash
./ctat-mutations-DV \
    --left pacbio_reads.fastq.gz \
    --is_long_reads \
    --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
    --sample_id my_sample \
    -O my_sample_out \
    --cpu 16
```

## Single-cell data

`--is_single_cells` turns on single-cell handling. From a BAM, the cell barcode and UMI are read
from BAM tags, by default `CB` and `XM`:

```bash
./ctat-mutations-DV \
    --bam aligned.bam \
    --is_single_cells \
    --cell_barcode_bam_tag CB \
    --umi_bam_tag XM \
    --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
    --sample_id my_sample \
    -O my_sample_out
```

From FASTQ, read names must be formatted `cellbarcode^UMI^readname`.

To call each cell cluster separately, use the [[Cluster-guided single-cell workflow]].

## Annotating an existing VCF

```bash
./ctat-mutations-DV --vcf my_calls.vcf.gz --sample_id my_sample \
    --genome_lib_dir /path/to/ctat_genome_lib_build_dir -O my_sample_out
```

Add `--filter_ready_vcf` if the VCF is already annotated and only the cancer report is wanted.

## Options

### DeepVariant

| option | default | |
|---|---|---|
| `--deepvariant_shards` | 18 | parallel shards inside DeepVariant |
| `--output_gvcf` | off | also write a gVCF |
| `--deepvariant_use_gpu` | off | use the GPU DeepVariant image where the environment supports it |
| `--variant_scatter_count` | | number of parallel calling jobs |
| `--intervals` | | restrict calling to target regions |

### General

| option | |
|---|---|
| `--cpu` | CPUs for multi-threaded steps (STAR, annotation) |
| `--no_mark_duplicates` | skip duplicate marking |
| `--star_limitBAMsortRAM` | STAR's BAM-sort memory limit |
| `--extra_fasta` | an extra sequence (e.g. a viral genome) to align and call against |
| `--no_annotate_variants` | call only, no annotation |
| `--pon` | panel of normals: `auto` (default), a panel name, your own VCF, or `none`; see [[Variant annotation]] |
| `--no_cravat` | skip OpenCRAVAT; this also skips the cancer report, which relies on it |
| `--no_filter_cancer_variants` | skip the cancer report |
| `--version` | print the version |

## Resources

- CPU: 16 or more cores recommended
- Memory: 32-64 GB
- GPU (optional): an NVIDIA T4 or better speeds DeepVariant up substantially
- Disk: about 2-3 times the input BAM size
