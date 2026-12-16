# Installation

ctat-mutations-DV is a WDL workflow. Its tools run in Docker images: ours,
`trinityctat/ctat_mutations_dv`, and Google's DeepVariant image. The `ctat-mutations-DV` driver
script sets up the workflow inputs from the CTAT genome lib and runs it with Cromwell.

If you work on Terra, you don't need any of this: see [[Running on Terra]].

## Requirements

- Docker (or Singularity / Apptainer)
- Java, to run Cromwell
- Python 3
- The CTAT genome lib, with its mutation lib (below)

## Get the code

```bash
git clone --recursive https://github.com/MethodsDev/ctat-mutations-DV.git
cd ctat-mutations-DV
./download_cromwell.sh
```

## The CTAT genome lib

ctat-mutations-DV uses the CTAT genome lib (reference genome, STAR and minimap2 indexes) together
with its mutation lib (`ctat_mutation_lib/`), which holds the annotation resources.

1. Download the GRCh38 plug-n-play genome lib,
   `GRCh38_gencode_v22_CTAT_lib_Mar012021.plug-n-play.tar.gz`, from
   https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/__genome_libs_StarFv1.10/ and unpack it.
2. Install the mutation lib into the genome lib with `install-mutation-lib`, from
   [ctat-genome-lib-builder](https://github.com/TrinityCTAT/ctat-genome-lib-builder). It reads the
   list of releases from the CTAT resource catalog, downloads the current GRCh38 mutation lib
   (Dec2026), checks its md5, unpacks it to `ctat_mutation_lib/`, and builds the derived files
   ctat-mutations-DV needs: `ref_genome.dict`, `ref_annot.splice_adj.bed.gz`, `refGene.sort.bed.gz`,
   `ref_genome.fa.mm2` and `ref_annot.gtf.mm2.splice.bed`. It takes about 15 minutes. The
   ctat-mutations-DV image has every tool it needs:

   ```bash
   git clone https://github.com/TrinityCTAT/ctat-genome-lib-builder.git

   docker run --rm -u $(id -u):$(id -g) \
       -v $PWD/ctat-genome-lib-builder:/builder:ro \
       -v /path/to/ctat_genome_lib_build_dir:/genome_lib \
       trinityctat/ctat_mutations_dv:latest \
       python3 /builder/util/ctat_genome_lib_manager.py install-mutation-lib \
           --genome_lib_dir /genome_lib --CPU 4
   ```

   - `status` (in place of `install-mutation-lib`) shows what is installed and whether a newer
     release exists.
   - Reruns are safe: an installed release is skipped. `--force` reinstalls it.
   - The replaced `ctat_mutation_lib/` is kept in `__lib_manager/previous/`; add
     `--no_keep_previous` to remove it instead.
   - `--skip <name>` leaves out an optional part of a release.

   COSMIC is not distributed. If you have a COSMIC license and put your own `cosmic.vcf.gz` in
   `ctat_mutation_lib/`, the installer copies it into the newly installed lib
   (`--no_carry_over_cosmic` leaves it out). See also the builder's
   [Upgrading and Supplementing an Installed CTAT Genome Lib](https://github.com/TrinityCTAT/ctat-genome-lib-builder/wiki/Upgrading-and-Supplementing-an-Installed-CTAT-Genome-Lib).

Release 6.0.0 can use three resources that the Dec2026 mutation lib does not include yet: the
OpenCRAVAT module library (`cravat_v3/`), AlphaMissense (`alphamissense.hg38.vcf.gz`) and the
REDIportal v3 RNA-editing library (the Dec2026 lib has the earlier REDIportal release as
`RNAediting.library.vcf.gz`). Without them, the OpenCRAVAT and AlphaMissense steps are skipped with
a warning, and RNA-editing annotation uses the earlier library without the `REDI_*` fields. To
build these files yourself, see [[Building the mutation lib]].

## Test run

```bash
cd testing/
make
```

This runs the pipeline on a small set of PacBio long reads, which takes about 20 minutes.

## Singularity / Apptainer

```bash
singularity build ctat_mutations_dv.simg docker://trinityctat/ctat_mutations_dv:latest
```
