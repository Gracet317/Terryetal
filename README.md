Agomelatine in TgF344-AD rats and human iPSC-derived neurons: RNA-seq analysis code

Code for the RNA-seq analyses in Terry et al., "[manuscript title]" ([journal], [year]).

The repository holds two independent analyses, each in its own folder:

Folder	Data	Analysis
rat/	Hippocampal bulk RNA-seq from TgF344-AD rats, agomelatine (AGO)-treated vs non-treated, females and males analysed separately (n = 5 per group)	DESeq2, volcano plots, GSEA
ipsc/	Bulk RNA-seq of human iPSC-derived cortical neurons (isogenic KOLF2.1J background: WT, PSEN2 N141I, APP V717I), DMSO vs 20 µM AGO, treatment started at day 14 or 21, harvest at day 35	DESeq2 (single model), volcano plots, heatmaps, GSEA, cross-start reversal test

Raw sequencing data and count tables are not stored here. They will be deposited in the Gene Expression Omnibus (GEO), accession [GSE number], on acceptance of the manuscript. Place the count tables in the working folder as described below before running the scripts.

Requirements

R (>= 4.3 recommended) with these packages:

DESeq2
clusterProfiler
org.Hs.eg.db (iPSC data, human annotation)
[org.Rn.eg.db] (rat data, rat annotation; remove if not used)
enrichplot
ComplexHeatmap
tidyverse (dplyr, tidyr, purrr, stringr, ggplot2)
readxl
ggrepel

Install the Bioconductor packages with BiocManager::install(c("DESeq2", "clusterProfiler", "org.Hs.eg.db", "enrichplot", "ComplexHeatmap")) and the rest with install.packages(). Record the exact versions used with sessionInfo(): [paste version numbers here].

Rat analysis (rat/)

[Script name(s), for example rat_DESeq2_GSEA.R.]

Input: [counts file name and format; one column per sample, genes in rows].
Filtering: genes were kept if they had at least 10 raw counts in at least 5 of the 10 samples in each sex-specific analysis.
Differential expression: DESeq2 Wald test, run separately for females and males (AGO-treated vs non-treated). P values were adjusted with the Benjamini-Hochberg procedure. Differentially expressed genes: adjusted P <= 0.1 and |log2 fold-change| >= 0.1.
GSEA: clusterProfiler gseGO on all tested genes ranked by the DESeq2 Wald statistic; enrichment P values adjusted with Benjamini-Hochberg (adjusted P < 0.05).
Output: [list the files written: DEG tables, volcano plots, GSEA tables].
iPSC analysis (ipsc/)

iPSC_all_comparisons.Rmd runs every comparison in one DESeq2 model (~ 0 + group, where group combines line, treatment and start), so all contrasts share the same dispersion estimates. Run the chunks in order.

Set the working folder. In the setup chunk, change the root.dir path to the folder that holds Raw_counts_complied.xlsx. No other path needs editing.
Input: Raw_counts_complied.xlsx, with genes (Ensembl IDs) in the Gene column and one column per sample. Sample names encode start, genotype and treatment (for example D14APP20uMAGO1 or D21PSEN2N141IDMSO2); the script reads the sample table from them.
Filtering: genes were kept if they had at least 10 raw counts in at least 3 samples (the smallest group size).
Differential expression: DESeq2 Wald test, Benjamini-Hochberg adjustment. Differentially expressed genes: adjusted P <= 0.05 and |log2 fold-change| >= 0.5. The fold-change threshold was set after inspecting the data.
Comparisons: for each line (APP, PSEN2) and each start (D14, D21): mutant vs WT (disease), AGO-treated mutant vs WT, and AGO vs DMSO within the mutant line.
GSEA: clusterProfiler gseGO on all tested genes ranked by the Wald statistic, Benjamini-Hochberg adjusted (adjusted P < 0.05). This is chunk 6b, which is skipped by "Run All" and has to be run by hand.
Reversal test: chunk 7b tests whether the 200 most up- and 200 most down-regulated genes (by Wald statistic) in mutant vs WT neurons at one treatment start are shifted in the AGO-vs-DMSO ranking at the other start (GSEA, independent samples). This does not depend on the DEG cutoff.
Output (written to iPSC_results/): filtered DESeq2 results for all genes, significant-gene tables, volcano plots, heatmaps, a DEG count summary, variance-stabilised counts, PCA plots, GSEA tables and the reversal-test results.

## Citation

If you use this code, please cite the paper: [full citation and DOI when available].


## Contact

Contact Dr. Maria Figueiredo-Pereira pereira@genectr.hunter.cuny.edu 
