# Building the mutation lib

Most users should download the prebuilt lib (see [[Installation]]). This page is for rebuilding
or updating the annotation resources. The scripts are in
[mutation_lib_prep/](https://github.com/MethodsDev/ctat-mutations-DV/tree/master/mutation_lib_prep),
and the build notes for the older resources (dbSNP, gnomAD, repeats) are in
[mutation_lib_prep/__notes.md](https://github.com/MethodsDev/ctat-mutations-DV/blob/master/mutation_lib_prep/__notes.md).

## OpenCRAVAT module library

```bash
mutation_lib_prep/build_cravat_lib.sh OUT_DIR
```

This writes `OUT_DIR/cravat_v3/` and `OUT_DIR/cravat_v3.tar.gz`. It needs Python 3.9 or later and
network access to the OpenCRAVAT store. It is the only step that contacts OpenCRAVAT; the pipeline
itself runs offline. Module versions are pinned in the script and recorded in
`cravat_v3/MANIFEST.tsv`. Copy `cravat_v3/` into `ctat_mutation_lib/`.

See [Variant annotation: Licensing](Variant-annotation#licensing) for the licensing of some modules.

## AlphaMissense

Download `AlphaMissense_hg38.tsv.gz` from https://zenodo.org/records/10813168, then:

```bash
mutation_lib_prep/alphamissense_to_vcf.py AlphaMissense_hg38.tsv.gz --ref_fai ref_genome.fa.fai \
    | bgzip -@4 > alphamissense.hg38.vcf.gz
tabix -p vcf alphamissense.hg38.vcf.gz
```

## RNA editing (REDIportal v3)

```bash
curl -O https://rediportal.cloud.ba.infn.it/download/TABLE1_hg38_v3.txt.gz
mutation_lib_prep/rediportal_to_vcf.py --atlas TABLE1_hg38_v3.txt.gz --ref_fai ref_genome.fa.fai --out /dev/stdout \
    | bcftools norm -c x -f ref_genome.fa -Oz -o RNAediting.library.vcf.gz
tabix -p vcf RNAediting.library.vcf.gz
bcftools index -c RNAediting.library.vcf.gz
```

`bcftools norm -c x` drops the sites whose reference base disagrees with the genome, about 42,000
of 15.7 million, most of them strand flips.
