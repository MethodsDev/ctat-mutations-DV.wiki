# Setting up the CTAT genome lib

ctat-mutations-DV needs a CTAT genome lib (reference genome, annotation, STAR index) with the CTAT
mutation lib installed in it (`ctat_mutation_lib/`: dbSNP, gnomAD, RNA-editing sites, repeats, and
the OpenCRAVAT and AlphaMissense resources).

The mutation lib is installed by `ctat_genome_lib_manager.py`, from
[ctat-genome-lib-builder](https://github.com/TrinityCTAT/ctat-genome-lib-builder). From release
6.0.1 the ctat-mutations-DV image includes it at
`/usr/local/src/ctat-mutations/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py`, together
with every tool it needs. It reads the list of releases from the
[CTAT resource catalog](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/ctat_resource_catalog.json),
downloads the current release, checks its md5, and builds the files ctat-mutations-DV derives from
the genome lib.

## New installation

1. Download and unpack the GRCh38 plug-n-play genome lib
   `GRCh38_gencode_v22_CTAT_lib_Mar012021.plug-n-play.tar.gz` from
   https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/__genome_libs_StarFv1.10/.
   This is the genome lib ctat-mutations-DV is tested with.

2. Install the mutation lib into it:

   ```bash
   GENOME_LIB=/path/to/GRCh38_gencode_v22_CTAT_lib_Mar012021.plug-n-play/ctat_genome_lib_build_dir

   docker run --rm -u $(id -u):$(id -g) -v ${GENOME_LIB}:/genome_lib \
       trinityctat/ctat_mutations_dv:latest \
       python3 /usr/local/src/ctat-mutations/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py \
           install-mutation-lib --genome_lib_dir /genome_lib --CPU 4
   ```

   This takes about 15 minutes plus the download. It unpacks the mutation lib to
   `ctat_mutation_lib/` and builds `ref_genome.dict`, `ctat_mutation_lib/ref_annot.splice_adj.bed.gz`,
   `refGene.sort.bed.gz`, `ref_genome.fa.mm2` and `ref_annot.gtf.mm2.splice.bed` where they are missing.
   The genome lib directory must be writable.

With Singularity / Apptainer:

```bash
singularity exec -e -B ${GENOME_LIB}:/genome_lib ctat_mutations_dv.simg \
    python3 /usr/local/src/ctat-mutations/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py \
        install-mutation-lib --genome_lib_dir /genome_lib --CPU 4
```

## Upgrading an installed genome lib

Check what is installed and whether there is a newer release:

```bash
docker run --rm -u $(id -u):$(id -g) -v ${GENOME_LIB}:/genome_lib \
    trinityctat/ctat_mutations_dv:latest \
    python3 /usr/local/src/ctat-mutations/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py \
        status --genome_lib_dir /genome_lib
```

Then run the same `install-mutation-lib` command as above. It replaces `ctat_mutation_lib/` with the
current release:

- The replaced `ctat_mutation_lib/` is kept in `__lib_manager/previous/`. Add `--no_keep_previous`
  to remove it instead.
- Reruns are safe: an installed release is skipped. `--force` reinstalls it.
- Optional parts whose md5 has not changed are kept rather than downloaded again.
- Every change is recorded in `ctat_genome_lib_manifest.json` in the genome lib directory.

Libs installed before December 2026 hold the July 2020 mutation lib. Upgrading to the current
release (Dec2026b) brings in the REDIportal v3 RNA-editing sites (with the `REDI_*` fields), the
OpenCRAVAT 3 module library (`cravat_v3/`) and AlphaMissense, removes COSMIC (unless you supply your
own, below), and rebuilds `ref_annot.splice_adj.bed.gz` with a fixed script that includes the
splice sites of every isoform. The old OpenCRAVAT 2 library (`cravat/`) is no longer used.

## The OpenCRAVAT module library

The OpenCRAVAT module library (`cravat_v3/`, a 5.5 GB download, about 20 GB unpacked) is installed
by default. To leave it out, add `--skip cravat_v3`:

```bash
... install-mutation-lib --genome_lib_dir /genome_lib --CPU 4 --skip cravat_v3
```

Without it, ctat-mutations-DV skips the OpenCRAVAT step with a warning, and the cancer variant
report has no CHASMplus, VEST, CIViC, ClinVar or cancer-hotspot annotation. CHASMplus and VEST are
free for academic and non-commercial use; commercial users should arrange a license with OpenCRAVAT
(https://opencravat.org), or skip the library or run with `--no_cravat`.

## COSMIC

COSMIC is not distributed, and ctat-mutations-DV no longer annotates with it. If you have a COSMIC
license and keep your own `cosmic.vcf.gz` in `ctat_mutation_lib/`, the installer copies it into
the newly installed lib (`--no_carry_over_cosmic` leaves it out).

## More

- [Upgrading and Supplementing an Installed CTAT Genome Lib](https://github.com/TrinityCTAT/ctat-genome-lib-builder/wiki/Upgrading-and-Supplementing-an-Installed-CTAT-Genome-Lib)
  (ctat-genome-lib-builder wiki)
- To build the mutation lib resources yourself: [[Building the mutation lib]]
