# Variant annotation

After calling, each variant is annotated from resources in the CTAT mutation lib
(`ctat_mutation_lib/`). Each step can be turned off in the WDL (`incl_<step>=false`), and any
step whose resource file is missing is skipped. The fields each step writes are listed in
[[Output files]].

| step | resource | WDL switch |
|---|---|---|
| Functional consequence | SnpEff | `incl_snpEff` |
| Known variants | dbSNP | `incl_dbsnp` |
| Population frequency | gnomAD | `incl_gnomad` |
| RNA editing | REDIportal v3 | `incl_rna_editing` |
| Repeats | UCSC RepeatMasker | `incl_repeats` |
| Homopolymers and sequence entropy | reference genome | `incl_homopolymers` |
| Distance to splice junctions | reference annotation | `incl_splice_dist` |
| Missense pathogenicity | AlphaMissense | `incl_alphamissense` |
| Likely sequencing artifacts | panel of normals (PoN) | `pon=none` in the Terra workflow; leave out `pon_vcf` elsewhere |
| Clinical and cancer databases | OpenCRAVAT | `incl_cravat` |

## RNA editing (REDIportal v3)

Known A-to-I editing sites come from REDIportal v3: about 15.6 million hg38 sites observed in GTEx
and TCGA RNA-seq. Besides the `RNAEDIT` flag, each site carries the number of GTEx samples
(`REDI_NSAMPLES`) and TCGA samples (`REDI_NTCGA`) in which it is edited, and its context
(`REDI_TYPE`: ALU, other repeat, or non-repetitive).

REDIportal also contains some common germline SNPs. If you use `RNAEDIT` to explain an A>G or T>C
call, check `gnomad_AF` as well.

## AlphaMissense

Every missense SNV gets its AlphaMissense pathogenicity score (`AM_SCORE`, 0-1), its class
(`AM_CLASS`: likely_benign below 0.34, likely_pathogenic above 0.564, ambiguous in between), the
amino-acid change (`AM_PROTEIN`) and the canonical transcript that was scored (`AM_TRANSCRIPT`).
The AlphaMissense predictions are licensed CC BY 4.0.

## Flagging likely artifacts: panels of normals (PoN)

The CTAT mutation lib has a panel of normals for each sequencing technology below. The panels reflect
likely sequencing artifacts, as perceived from tech-matched data sets. A call that matches a panel
allele exactly gets two counts, which flag it as a likely artifact:

- `PON_N`: how many panel samples had the same call
- `PON_N_LOWVAF`: how many of those had it at a low allele fraction, as artifacts usually are

**Nothing is filtered.** The counts are there for you to weigh; higher counts mean the same call recurred
in more samples. Known RNA-editing sites are also in the panels, so check `RNAEDIT` too. A call without
the counts is not thereby shown to be real.

By default (`auto`) the panel is chosen from your settings:

| data | command options | Terra inputs | panel |
|---|---|---|---|
| bulk short reads | default | default | `illumina_bulk` |
| bulk long reads | `--is_long_reads` | `is_long_reads` | `bulk_kinnex` |
| single-cell long reads | `--is_long_reads --is_single_cells` | `is_long_reads`, `singlecell_mode` | `sc_kinnex_10x` |
| single-cell short reads | `--is_single_cells` | `singlecell_mode` | none available |

The long-read panels are for PacBio Kinnex. For other long reads, such as Nanopore, use `none`.

To choose for yourself, set `--pon` (or `pon` on Terra) to a panel name or `none`. To use your own
bgzipped, indexed VCF, give its path to `--pon`, or set `pon_vcf` and `pon_vcf_index` on Terra. The
VCF header line `##ctat_mutations_DV_PoN` names the panel that was used.

If the command finds no panel in your mutation lib, it prints a warning and carries on without one. To
add the panels, rerun `install-mutation-lib` (see [[Installation]]).

## OpenCRAVAT

[OpenCRAVAT](https://opencravat.org) 3.2.4 adds:

- **ClinVar**: clinical significance, oncogenicity, and somatic clinical impact
- **CIViC**: curated clinical-evidence variants
- **Cancer Hotspots**: recurrent mutation hotspots in tumours
- **CHASMplus**: cancer driver missense prediction
- **VEST**: functional impact prediction
- **MuPIT**: links to protein-structure views

OpenCRAVAT is on by default. It runs entirely offline from a prebuilt module library,
`ctat_mutation_lib/cravat_v3` (or `cravat_v3.tar.gz` on Terra): nothing is installed, downloaded
or reported back to a server while the pipeline runs. If the library is not present, the step is
skipped. To turn it off, use `--no_cravat` with the wrapper, or `incl_cravat=false` in the WDL.

### Licensing

Some OpenCRAVAT modules, notably CHASMplus and VEST, are free for academic and non-commercial use
only.

- **Academic and non-commercial users** need not do anything.
- **Commercial users** should contact OpenCRAVAT (https://opencravat.org) to arrange licensing
  before using these annotations, or run with OpenCRAVAT turned off.

## COSMIC

COSMIC annotation was removed in release 6.0.0, because COSMIC's license does not allow us to
redistribute its data. The cancer report now draws on ClinVar, CIViC, Cancer Hotspots, CHASMplus
and VEST instead.
