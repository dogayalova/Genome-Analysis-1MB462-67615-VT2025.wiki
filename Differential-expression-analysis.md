## HTSeq ANALYSIS

### METHODS

HTSeq was used to count the number of reads mapping to genomic features. In the paper, RNA-seq libraries were prepared using the ScriptSeq Complete Kit (Bacteria). This kit employs a strand-specific protocol that retains the directionality of the original RNA transcripts. Thus, to accurately count reads with HTSeq while considering strand specificity, I tried setting the --stranded parameter to reverse. Also used flags in the htseq-count command to specify other parameters. Moreover, I converted pacbio_assembly.gff to .gtf format with AGAT. Also, I had problems with disc space, so I had to direct the out and err files to the OUTDIR. This approach resulted in low quality (low no-feature count) and I had to fix this code. 

Next, I fixed the code and got it to work properly. I used the original .gff file from the prokka annotation and set the strand to yes. 

```python

htseq-count -f bam -r pos -s yes -t CDS -i ID $BAMDIR/ERR1797972_mapped.sorted.bam $GFF > $OUTDIR/ERR1797972_counts_yes.txt

```

### RESULTS 

```python
ERR1797969_counts_yes.txt
__no_feature	4198810
__ambiguous	554950
__too_low_aQual	237392
__not_aligned	234207
__alignment_not_unique	0


ERR1797970_counts_yes.txt
__no_feature	4526935
__ambiguous	658750
__too_low_aQual	280865
__not_aligned	247849
__alignment_not_unique	0


ERR1797971_counts_yes.txt
__ambiguous	588175
__too_low_aQual	262464
__not_aligned	246122
__alignment_not_unique	0


ERR1797972_counts_yes.txt
__no_feature	993164
__ambiguous	1025284
__too_low_aQual	159269
__not_aligned	197729
__alignment_not_unique	0


ERR1797973_counts_yes.txt
EJCDLKNP_03182	120
__no_feature	974518
__ambiguous	1124178
__too_low_aQual	149475
__not_aligned	187421
__alignment_not_unique	0

ERR1797974_counts_yes.txt
__no_feature	938370
__ambiguous	961970
__too_low_aQual	139659
__not_aligned	172093
__alignment_not_unique	0
```


![image](https://github.com/user-attachments/assets/4f73829f-d2d5-43bf-a84d-a09d7b8ed18e)
_Figure._ Average read counts calculated on RStudio, using ERR1797969-ERR1797974 read data per gene.

The distribution of read counts per gene is highly skewed, with most genes showing low to moderate expression and a few genes, such as tuf2, exhibiting extremely high expression levels. Based on this, we can consider genes with ≥10 reads as being expressed at a minimal level. Most genes in the dataset are expressed to some degree, indicating overall transcriptome coverage is good. In addition, the number of reads with no feature detection were relatively low (around 4198810).

The use of tufA as a housekeeping control in the paper provides a biological benchmark for strong expression. tuf2, a housekeeping gene, showed the highest read count among all genes, which is expected due to its essential role in translation and consistent expression across all conditions. This also confirms the biological validity of the RNA-seq data.




## DESeq2 ANALYSIS

## METHODS

Next, I performed DESeq2 analysis with the HTSeq count results to analyze which genes are significantly up- or downregulated between different experimental conditions. I used an R script for this. Also, I plotted a volcano and a MA plot. The code can be found [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/blob/main/code/deseq2_analysis.R).

The p value is chosen as 0.05 for selecting significant genes. It is a sensitive parameter since a strict threshold (p < 0.01) reduces false positives but may miss true differences (false negatives). A looser threshold (p < 0.05 or p < 0.1) increases sensitivity but risks including false positives. At this point, multiple testing correction (FDR-adjusted p-values) is essential to control false discovery because the chosen p-value cutoff directly affects the number of significant genes reported and how biologically meaningful the results are. In that sense, DESeq2 performs multiple testing correction using the Benjamini-Hochberg method by default and reports the adjusted p-values (padj) which reflects false discovery rate (FDR) control across all tested genes. The volcano plot below is created using padj values, and the upregulated/downregulated genes list is created regarding primarily log2FoldChange values and then padj values. 

Obtained csv file from the DESeq2 analysis is further analysed on RStudio. By categorizing the genes regarding log2FoldChange > 1 and log2FoldChange < -1, down and upregulated genes in comparison of BH and Serum were obtained. Then the original gene names were found by comparing the codename from the "pacbio_Assembly.tsv" file. 


### RESULTS 


_Table 1._ Upregulated Genes Found in Serum Compared to BHI.

| Locus Tag       | Type | Length | Gene   | EC Number  | COG      | Product Description                                                  | Fold HSerum/BHI RNA-Seq | q HSerum/BHI RNA-Seq |
|-----------------|------|--------|--------|------------|----------|----------------------------------------------------------------------|-------------------------|----------------------|
| EJCDLKNP_00593  | CDS  | 255    | purS   | 6.3.5.3    | COG1828  | Phosphoribosylformylglycinamidine synthase subunit PurS               | 664.8573                  | 6.038367e-295         |
| EJCDLKNP_00592  | CDS  | 672    | purQ   | 6.3.5.3    | COG0047  | Phosphoribosylformylglycinamidine synthase subunit PurQ               | 542.6755                  | 9.993160e-74          |
| EJCDLKNP_00594  | CDS  | 729    | purC   | 6.3.2.6    | COG0152  | Phosphoribosylaminoimidazole-succinocarboxamide synthase              | 503.7321                 | 2.668349e-118         |
| EJCDLKNP_00591  | CDS  | 2223   | purL   | 6.3.5.3    | COG0046  | Phosphoribosylformylglycinamidine synthase subunit PurL               | 469.7212                  | 4.662704e-90          |
| EJCDLKNP_00590  | CDS  | 1440   | purF   | 2.4.2.14   |          | Amidophosphoribosyltransferase                                        | 431.2677                  | 6.296650e-156         |
| EJCDLKNP_00589  | CDS  | 1053   | purM   | 6.3.3.1    | COG0150  | Phosphoribosylformylglycinamidine cyclo-ligase                        | 335.741                  | 1.350596e-259         |
| EJCDLKNP_00587  | CDS  | 1536   | purH   |            |          | Bifunctional purine biosynthesis protein PurH                         | 321.8465                 | 1.539872e-170         |
| EJCDLKNP_00586  | CDS  | 1275   | purD   | 6.3.4.13   | COG0151  | Phosphoribosylamine--glycine ligase                                   | 302.0742                  | 3.339377e-182         |
| EJCDLKNP_00588  | CDS  | 579    | purN   | 2.1.2.2    |          | Phosphoribosylglycinamide formyltransferase                           | 288.2277                 | 7.446970e-262         |
| EJCDLKNP_00533  | CDS  | 186    | hypothetical protein |        |          | hypothetical protein                                                  | 215.6242                  | 0.000000e+00          |
| EJCDLKNP_00314  | CDS  | 858    | gspA_1 |            | COG1442  | General stress protein A                                              | 174.8053                 | 0.000000e+00          |

<br class="Apple-interchange-newline">

_Table 2._ The differential expression results of the paper. Additional file 4. E745 genes that exhibited significant (q<0.001 and fold-change>2) differential expression in human serum, as determined by RNA-Seq. 

| Synonym         | Chromosome/Plasmid | Name   | Product                                              | Fold HSerum/BHI RNA-Seqa | q HSerum/BHI RNA-Seqb |
|-----------------|--------------------|--------|-----------------------------------------------------|--------------------------|-----------------------|
| EfmE745_01939   | Chromosome         | purL   | Phosphoribosylformylglycinamidine synthase 2       | 422.56                   | 0                     |
| EfmE745_01937   | Chromosome         | purM   | Phosphoribosylformylglycinamidine cyclo-ligase     | 322.70                   | 0                     |
| EfmE745_01935   | Chromosome         | purH   | Bifunctional purine biosynthesis protein PurH       | 287.82                   | 0                     |
| EfmE745_01934   | Chromosome         | purD   | Phosphoribosylamine--glycine ligase                 | 266.60                   | 0                     |
| EfmE745_01936   | Chromosome         | purN   | Phosphoribosylglycinamide formyltransferase         | 260.33                   | 0                     |
| EfmE745_01881   | Chromosome         | -      | hypothetical protein                                | 202.95                   | 0                     |
| EfmE745_01665   | Chromosome         | gspA_2 | General stress protein A                             | 197.50                   | 0                     |
| EfmE745_01664   | Chromosome         | gspA_1 | General stress protein A                             | 196.00                   | 0                     |
...
| EfmE745_01547   | Chromosome         | lacC_1 | Tagatose-6-phosphate kinase                          | 0.01                   | 0                     |



_Table 3._ Downregulated Genes Found in Serum Compared to BHI.

| Locus Tag       | Type | Length | Gene    | EC Number   | COG      | Product Description                                                   |
|-----------------|------|--------|---------|-------------|----------|------------------------------------------------------------------------|
| EJCDLKNP_01859  | CDS  | 1467   | lacS    |             | COG2190  | Lactose permease                                                     
| EJCDLKNP_00196  | CDS  | 915    | lacC_1  | 2.7.1.144   | COG1105  | Tagatose-6-phosphate kinase                                          
| EJCDLKNP_00844  | CDS  | 225    | acpA    |             | COG0236  | Acyl carrier protein                                                 
| EJCDLKNP_00843  | CDS  | 918    | fabD    | 2.3.1.39    | COG0331  | Malonyl CoA-acyl carrier protein transacylase                        
| EJCDLKNP_00197  | CDS  | 1932   | fruA_1  |             | COG1299  | PTS system fructose-specific EIIABC component                        
| EJCDLKNP_00842  | CDS  | 738    | fabG_2  | 1.1.1.100   |          | 3-oxoacyl-[acyl-carrier-protein] reductase FabG                      
| EJCDLKNP_00195  | CDS  | 753    | glcR    |             | COG1349  | HTH-type transcriptional repressor GlcR                              
| EJCDLKNP_00839  | CDS  | 420    | fabZ_2  | 4.2.1.59    | COG0764  | 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ               
| EJCDLKNP_00841  | CDS  | 1236   | fabF    | 2.3.1.179   | COG0304  | 3-oxoacyl-[acyl-carrier-protein] synthase 2                         
| EJCDLKNP_00840  | CDS  | 477    | accB    |             |          | Biotin carboxyl carrier protein of acetyl-CoA carboxylase            


<br class="Apple-interchange-newline">

There are in total 683 genes I found that exhibited significantly (q < 0.001, fold change in expression of >2 or <0.5 and hypothetical proteins not included) different expression between BH and heat-inactivated serum conditions. However, in the paper they found 860 genes under that condition. The .csv file of my filtered results with the above parameters, merged with the gene names and functions is accessible here [filtered_results.csv](https://github.com/user-attachments/files/20272770/filtered_results.csv).

<br class="Apple-interchange-newline">

<img width="617" alt="Screenshot 2025-05-09 at 10 28 36" src="https://github.com/user-attachments/assets/3e35507f-a54f-4cee-a68a-47bc11d461dd" />    

_Figure 1._ The MA Plot. The y axis shows the log fold change between two conditions (how much a gene’s expression goes up or down). The x axis shows the average expression level of a gene across those conditions. Genes that are differentially expressed, those that stand out far from the middle line (where log fold change is zero) are genes with significant changes. The MA plot also shows if there’s any bias related to expression level, for example if low-expressed genes behave differently.

![image](https://github.com/user-attachments/assets/63719dfe-d0c5-4d7d-969c-1e2ecc2d335f)  
_Figure 2._ The volcano plot shows 'log2FoldChange' on the x axis and 'padj' value on the y axis with pCutoff = 0.05. The significantly differentially expressed (upregulated) genes can be clearly seen as a line on the far right-hand side. 


![image](https://github.com/user-attachments/assets/e26925f6-c805-4ab1-94b6-bb91e88b7814)  
_Figure 3._ A cleaned version of the volcano plot with more strict cutoff values used in the paper (pCutoff = 0.001, FCcutoff = 2).


![igv_snapshot2](https://github.com/user-attachments/assets/1a84f9d0-41e2-4808-9a1c-ff2bfb18dc3b)   
_Figure 4._ Coverage plots of my RNA-seq data aligning to the assembled chromosome and plasmids are shown. The y-axis of each track represents read coverage on a log scale, and the x-axis indicates genomic position. Light blue (BHI) and orange (serum) tracks correspond to sequencing reads aligned to the assembly. A serum-induced region is highlighted as a gene cluster related to nucleotide biosynthesis (pur genes), visualized using three biological replicates. This plot replicates the original visualization from the corresponding study using my own data. Made with IGV.


<img width="703" alt="Screenshot 2025-05-19 at 11 56 42" src="https://github.com/user-attachments/assets/1ef960da-1ae6-44a8-8d5f-cd1752055e2a" />    ,

_Figure 5._ Results of the transcriptome analysis of E. faecium E745 in the paper ([source](https://pmc.ncbi.nlm.nih.gov/articles/PMC5699109/figure/Fig2/)).



### DISCUSSION

The same set of upregulated genes was identified in my analysis, with the majority belonging to the pur gene family. The pur family encodes enzymes involved in the de novo purine biosynthesis pathway, which is crucial for the synthesis of nucleotides required for DNA and RNA production. Given that E. faecium must adapt to nutrient-limited and stressful environments such as serum, the upregulation of purine biosynthesis genes likely reflects a metabolic adjustment to support increased nucleotide demand for survival and growth under these conditions.

The gene lacC_1 was the least differentially expressed gene (yet still significant) in both my results and those reported in the paper. lacC_1 encodes an enzyme involved in lactose catabolism, specifically in the breakdown of lactose derivatives. Its significant downregulation (largest negative log2 fold change) in serum suggests a reduced reliance on lactose metabolism when E. faecium is exposed to serum, where alternative carbon sources may predominate.

My top differentially expressed genes within the pur family differed slightly from the original study. I identified purS, purQ, and purC as the most significantly upregulated, while the original study highlighted purL, purM, and purH, which appeared subsequently in my ranked list. These differences are likely due to the use of different computational pipelines; I employed BWA for read alignment and Canu for genome assembly, whereas the paper used Rockhopper and Celera, respectively. Differences in algorithmic approaches can affect read mapping accuracy, assembly contiguity, and downstream gene expression quantification, thereby influencing differential expression results.

However, there is an interesting conclusion about this. In the paper by [Saxild & Nygaard (2000)](https://pubmed.ncbi.nlm.nih.gov/10784038/), they explain the distinct roles these genes play in the purine biosynthesis pathway. For example, PurS is thought to act as a hinge linking catalytic subunits or may have a specific catalytic role, but it is not essential for stabilizing PurQ and PurL, since these proteins can be functionally active without PurS. This suggests that PurS might have a regulatory or more like a conditional role that becomes more prominent under certain conditions, such as those in my experiment. That could be the reason that purS had the highest fold; surprisingly not a functional role but a structural role!

