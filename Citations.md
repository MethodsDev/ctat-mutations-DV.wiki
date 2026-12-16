# Citations

If you use ctat-mutations-DV, please cite the tools and resources your analysis relied on.

## Calling and alignment

- **DeepVariant**: Poplin R, et al. A universal SNP and small-indel variant caller using deep neural networks. Nat Biotechnol. 2018;36:983-987. doi:10.1038/nbt.4235
- **DeepVariant RNA-seq**: Qi W, et al. A deep-learning method for the accurate and fast calling of variants from RNA sequencing data. Bioinformatics Advances. 2023.
- **STAR**: Dobin A, et al. STAR: ultrafast universal RNA-seq aligner. Bioinformatics. 2013;29(1):15-21. doi:10.1093/bioinformatics/bts635
- **Minimap2**: Li H. Minimap2: pairwise alignment for nucleotide sequences. Bioinformatics. 2018;34(18):3094-3100. doi:10.1093/bioinformatics/bty191

## Annotation

- **SnpEff**: Cingolani P. Variant Annotation and Functional Prediction: SnpEff. Methods Mol Biol. 2022;2493:289-314. doi:10.1007/978-1-0716-2293-3_19
- **dbSNP**: Sherry ST, et al. dbSNP: the NCBI database of genetic variation. Nucleic Acids Res. 2001;29(1):308-311. doi:10.1093/nar/29.1.308
- **gnomAD**: Karczewski KJ, et al. The mutational constraint spectrum quantified from variation in 141,456 humans. Nature. 2020;581:434-443. doi:10.1038/s41586-020-2308-7
- **REDIportal v3**: D'Addabbo P, et al. REDIportal: toward an integrated view of the A-to-I editing. Nucleic Acids Res. 2025. doi:10.1093/nar/gkae1083
- **AlphaMissense**: Cheng J, et al. Accurate proteome-wide missense variant effect prediction with AlphaMissense. Science. 2023;381(6664):eadg7492. doi:10.1126/science.adg7492
- **OpenCRAVAT**: Pagel KA, et al. Integrated Informatics Analysis of Cancer-Related Variants. JCO Clin Cancer Inform. 2020;4:310-317. doi:10.1200/CCI.19.00132
- **CHASMplus**: Tokheim C, Karchin R. CHASMplus Reveals the Scope of Somatic Missense Mutations Driving Human Cancers. Cell Syst. 2019;9(1):9-23.e8. doi:10.1016/j.cels.2019.05.005
- **VEST**: Carter H, et al. Identifying Mendelian disease genes with the variant effect scoring tool. BMC Genomics. 2013;14(Suppl 3):S3. doi:10.1186/1471-2164-14-S3-S3
- **MuPIT**: Niknafs N, et al. MuPIT interactive: webserver for mapping variant positions to annotated, interactive 3D structures. Hum Genet. 2013;132(11):1235-1243. doi:10.1007/s00439-013-1325-0
- **ClinVar**: Landrum MJ, et al. ClinVar: improving access to variant interpretations and supporting evidence. Nucleic Acids Res. 2018;46(D1):D1062-D1067. doi:10.1093/nar/gkx1153
- **CIViC**: Griffith M, et al. CIViC is a community knowledgebase for expert crowdsourcing the clinical interpretation of variants in cancer. Nat Genet. 2017;49(2):170-174. doi:10.1038/ng.3774
- **Cancer Hotspots**: Chang MT, et al. Accelerating Discovery of Functional Mutant Alleles in Cancer. Cancer Discov. 2018;8(2):174-183. doi:10.1158/2159-8290.CD-17-0321

## Cluster-guided workflow

- **Beta-binomial background model (method)**: Muyas F, et al. De novo detection of somatic mutations in high-throughput single-cell profiling data sets. Nat Biotechnol. 2024. doi:10.1038/s41587-023-01863-z. ctat-mutations-DV uses its own implementation of this method.
- **BAM partitioning by cell cluster**: adapted from [LRAA](https://github.com/MethodsDev/LongReadAlignmentAssembler) (BSD-3-Clause).
