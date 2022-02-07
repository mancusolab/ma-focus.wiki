MA-FOCUS is a multi-ancestry version of FOCUS that takes as input across multiple ancestries:

1. GWAS summary statistics
2. reference LD
3. eQTL weight database.

Given these data, MA-FOCUS can fine-map in a tissue-agnostic or tissue-prioritized approach. 

Compared to original FOCUS approach, MA-FOCUS:

1. takes required data across multiple ancestries.
2. leverages number of genes in the genomic risk region from gencode as the prior probability for a gene to be causal (while you can still specify it as a fixed probability). 
3. has a better prior estimate on the variance of gene expression effects on complex traits.

The basic command for fine-mapping is

    focus finemap SUMSTATS_POP1:SUMSTATS_POP2 PLINK_REFLD_POP1:PLINK_REFLD_POP2 WEIGHT_DB_POP1:WEIGHT_DB2 --locations FINE_MAPPED_REGION

where `SUMSTATS` is the GWAS summary file, `PLINK_REFLD` is the path to PLINK-formatted genotype data for computing reference LD, and `WEIGHT_DB` is the path to a FOCUS weight database. Help on all the options and functionality can be listed by entering

    focus finemap --help

For example, the command to perform tissue-agnostic fine-mapping on chromosome 1 for GWAS summary data `LDL_2010.clean.sumstats.gz` using `1000G.EUR.QC.1` reference genotypes, and `gtex_v7.db` eQTL weights is given as,  

    focus finemap LDL_2010.clean.sumstats.gz 1000G.EUR.QC.1 gtex_v7.db --chr 1 --out LDL_2010.chr1

This command will scan `LDL_2010.clean.sumstats.gz` for risk regions and then perform TWAS+fine-mapping using LD estimated from plink-formatted `1000G.EUR.QC.1` and eQTL weights from `gtex_v7.db`.

To take the tissue-prioritized approach the flag `--tissue TISSUE` is added

    focus finemap LDL_2010.clean.sumstats.gz 1000G.EUR.QC.1 gtex_v7.db --chr 1 --tissue LIVER --out LDL_2010.chr1

FOCUS has the ability to generate a figure for each region that contains the predicted expression correlation, TWAS summary statistics and PIP for each gene. To do this add the `--plot` flag. 

    focus finemap LDL_2010.clean.sumstats.gz 1000G.EUR.QC.1 gtex_v7.db --chr 1 --tissue LIVER --plot --out LDL_2010.chr1

Here is an example image illustrating the local correlation structure, TWAS p-values, and PIPs for each model
<img src="https://github.com/bogdanlab/focus/blob/master/example.png" width=750>

The output from the finemap operation is a table:
  
| Column | Description |
| ------ | ----------- |
| ens_gene_id | Ensembl gene ID |
| ens_tx_id | Ensemble transcript ID |
| mol_name | Name of the gene/linc/pseudogene |
| tissue | Tissue the original expression was measured in |
| ref_name | Name of the QTL reference panel |
| type | Type of molecular feature (gene, lncRNA, lincRNA, pseudogene) |
| chrom | Chromosome |
| tx_start | Transcription start site |
| tx_stop | Transcription stop site |
| inference | Inference procedure for model (e.g., LASSO, BSLMM) |
| cv.R2 | Cross-validation predictive Rsquared |
| cv.R2.pval | P-value of the Cross-validation |
| twas_z | Marginal TWAS Z score |
| pip | Marginal posterior inclusion probability |
| in_cred_set | Flag indicating whether or not model is included in the credible set |
| region | Identifier for the genomic region |

We recommend using reference LD from [LDSC](https://data.broadinstitute.org/alkesgroup/LDSCORE/1000G_Phase3_plinkfiles.tgz).

We recommend using a multiple tissue, multiple eQTL reference panel weight database [here](https://www.dropbox.com/s/ep3dzlqnp7p8e5j/focus.db?dl=0). This combines GTExv7 weights from PrediXcan with METSIM, NTR, YFS, and CMC weights from FUSION software into a single usable database for FOCUS.

