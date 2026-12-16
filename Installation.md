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
2. Add the mutation lib supplement, following the
   [ctat-mutations installation instructions](https://github.com/TrinityCTAT/ctat-mutations/wiki/CTAT-mutations-installation).

### Files added in 6.0.0

Release 6.0.0 uses three resources that are not in the July 2020 mutation lib supplement:

| file in `ctat_mutation_lib/` | used for | if absent |
|---|---|---|
| `cravat_v3/` | OpenCRAVAT 3.x module library | OpenCRAVAT step skipped |
| `alphamissense.hg38.vcf.gz` (+ `.tbi`) | AlphaMissense scores | step skipped |
| `RNAediting.library.vcf.gz` (+ `.csi`) | REDIportal v3 RNA-editing sites | the older library still works, without the `REDI_*` fields |

Each step is skipped with a warning when its file is missing, so an older lib still runs. To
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
