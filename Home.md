# ctat-mutations-DV

ctat-mutations-DV finds and annotates variants in RNA-seq data. It calls variants with Google
DeepVariant's RNA-seq models, annotates them with population, RNA-editing, repeat and clinical
resources, and writes a report of the variants most likely to matter in cancer.

It handles:

- **Illumina short reads**, aligned with STAR
- **PacBio long reads** (Kinnex / MAS-Iso-Seq), aligned with minimap2
- **Single-cell data**, including a cluster-guided workflow that calls each cell cluster
  separately so that variants confined to one population are not diluted away

## Where to start

| | |
|---|---|
| [[Installation]] | Docker, the CTAT genome lib, and a test run |
| [[Setting up the CTAT genome lib]] | Install or upgrade the mutation lib with the installer in the image |
| [[Running ctat-mutations-DV]] | Command-line usage and the main options |
| [[Output files]] | What the pipeline writes, and the annotation fields in the VCF |
| [[Variant annotation]] | The annotation resources, including OpenCRAVAT licensing |
| [[Cluster-guided single-cell workflow]] | Per-cluster calling for single-cell data |
| [[Running on Terra]] | The preconfigured cloud workflow |
| [[Building the mutation lib]] | How the annotation resources are prepared |
| [[Citations]] | Tools and resources to cite |

Release notes are in [CHANGELOG.txt](https://github.com/MethodsDev/ctat-mutations-DV/blob/master/CHANGELOG.txt).

## Getting help

Please open an issue at https://github.com/MethodsDev/ctat-mutations-DV/issues.
