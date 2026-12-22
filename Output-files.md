# Output files

## Files

| file | contents |
|---|---|
| `{sample_id}.deepvariant.init.vcf.gz` | all DeepVariant calls |
| `{sample_id}.deepvariant.PASS.vcf.gz` | calls that pass DeepVariant's filters |
| `{sample_id}.deepvariant.g.vcf.gz` | gVCF, with `--output_gvcf` |
| `{sample_id}.deepvariant.annotated.vcf.gz` | PASS calls with all annotations |
| `{sample_id}.deepvariant.cancer.vcf` | variants selected for the cancer report |
| `{sample_id}.deepvariant.cancer.tsv` | the cancer report as a table |
| `{sample_id}.cancer.igvjs_viewer.html` | interactive IGV report of the cancer variants |
| `{sample_id}.single_cell_variant_report.tsv.gz` | per-cell variant evidence, in single-cell mode (in the cluster-guided workflow, for the full-sample arm) |
| `{sample_id}.variant-ready.bam` | the alignment DeepVariant was run on |

## Annotation fields in the VCF

Each step adds INFO fields. See [[Variant annotation]] for the sources.

| field | source | meaning |
|---|---|---|
| `ANN` | SnpEff | functional consequence per transcript |
| `GENE` | SnpEff | gene name(s) |
| `RS` | dbSNP | dbSNP identifier |
| `gnomad_AF`, `gnomad_RS` | gnomAD | population allele frequency |
| `RNAEDIT` | REDIportal | a known RNA-editing site |
| `REDI_NSAMPLES`, `REDI_NTCGA`, `REDI_TYPE` | REDIportal v3 | GTEx and TCGA samples edited at the site; context ALU / REP / NONREP |
| `RPT` | RepeatMasker | repeat family |
| `Homopolymer`, `Entropy` | reference sequence | homopolymer nearby; sequence entropy around the site |
| `SPLICEADJ`, `DJ` | reference annotation | near an exon boundary; distance to the closest junction |
| `AM_SCORE`, `AM_CLASS`, `AM_PROTEIN`, `AM_TRANSCRIPT` | AlphaMissense | missense pathogenicity score and class |
| `PON_N`, `PON_N_LOWVAF` | panel of normals | panel samples with the same call; how many had it at a low allele fraction |
| `chasmplus_*`, `vest_*` | OpenCRAVAT | CHASMplus and VEST scores and p-values |
| `clinvar_*` | OpenCRAVAT | ClinVar significance, oncogenicity and somatic clinical impact |
| `civic_*` | OpenCRAVAT | CIViC curated variant |
| `cancer_hotspots_*` | OpenCRAVAT | Cancer Hotspots recurrence |
| `mupit_link` | OpenCRAVAT | link to a 3D protein-structure view |
| `VPR`, `TPR`, `VAF`, `TCR`, `TDM`, `MMF`, `VMMF`, `PctExtPos` | read evidence | supporting and total reads, allele fraction, duplicates, multi-mapping, read-end position |

## The cancer report

A variant goes into the cancer report when it is absent from gnomAD or has an allele frequency
below 0.01 there, and meets at least one of:

- CHASMplus or VEST p-value 0.05 or below
- ClinVar pathogenic or likely pathogenic (not conflicting)
- ClinVar oncogenic or likely oncogenic
- ClinVar somatic clinical impact Tier I or Tier II
- a CIViC curated variant
- a Cancer Hotspots site

The report table (`cancer.tsv`) has these columns: chromosome, position, ref, alt, gene, depth,
QUAL, mapping quality, AlphaMissense score, class and protein change, ClinVar significance,
oncogenicity and somatic impact, CIViC id, Cancer Hotspots samples, CHASMplus and VEST p-values,
and the MuPIT link.

The AlphaMissense columns are informational: they don't change which variants are selected.
