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

ctat-mutations-DV needs a CTAT genome lib with the CTAT mutation lib installed in it. Download the
GRCh38 plug-n-play genome lib and install the mutation lib with the installer included in the
image (release 6.0.1 and later): see [[Setting up the CTAT genome lib]], which also covers
upgrading an installed lib.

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
