_Reads quality control_

1. How is the quality of your data?

Results and interpretation can be found [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly). The raw Illumina reads display excellent quality. Only problem could be the drop in quality toward the ends, particularly at the second pairs of reads, such as in E745-1.L500_SZAXPI015146-56_2_clean.fq.gz. However, read 2 generally shows lower quality towards the end because it is sequenced after Read 1. As the sequencing run progresses, the overall accuracy can decrease due to signal decay and reagent wear, leading to reduced quality in the second read.

2. How important is read preprocessing for downstream analyses and why?

Read preprocessing is a critical step in RNA-seq and genome assembly workflows because it directly impacts the accuracy and reliability of downstream analyses. Poor-quality bases, adapter contamination, or overly short reads can lead to errors in mapping, misassemblies, or incorrect quantification. Trimming improves overall read quality and ensures that only high confidence data is used in alignment, assembly, and annotation. However, over-trimming can remove valuable sequence information and result in fragmented assemblies or reduced coverage. Therefore, careful preprocessing with well-chosen parameters is essential to maintain a balance between quality and data retention.



3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

For my Illumina trimmed paired reads, Sequence Length Distribution was the main erroneous feature. The reason for that was the trimming step eliminated all variations of lengths in the reads, and all reads were uniformly 90 bp long. The major problems they can cause is lowering the assembly coverage depth, and resulting in poor alignment in the further analysis. However, the most fails were with the R2 unpaired reads with modules like:
* per tile sequence quality -> can cause misalignment or false variants in reads from those tiles
* per sequence GC content -> can cause misleading biological interpretations (over- or under-representing GC-rich/poor genes)
* overrepresented sequences -> can cause misleading sequencing depth, reduced effective read count, poor mapping and quantification
* per sequence quality scores -> can cause less reliable mapping, inaccurate expression estimates or variant calls

These likely stem from the relatively harsh trimming parameters (particularly SLIDINGWINDOW:4:15 and MINLEN=36) which may have led to the loss of shorter but potentially valuable reads and introduced imbalances in sequence composition. Trimming too much can compromise read depth and coverage, especially in hybrid assemblies where short reads play a key role in polishing. Also, R2 reads are more prone to errors as mentioned in the wiki. However, paired reads had fewer warnings, and assembly was performed with them. I previously commented on all fails/warnings and they can be found in the wiki for both Illumina and RNA reads.

_Reads preprocessing_

4. How many reads have been discarded after trimming?

From trim.err file:
```
Input Read Pairs: 1666667 
Both Surviving: 1594759 (95.69%) 
Forward Only Surviving: 70803 (4.25%) 
Reverse Only Surviving: 432 (0.03%) 
Dropped: 673 (0.04%)
```
Thus, 673 reads have been discarded.


5. How can this affect your future analyses and results?

Discarding too many reads after trimming can negatively impact downstream analyses by reducing read coverage, which may lead to missing low-abundance genes or transcripts. It can also affect the accuracy of gene expression quantification, decrease statistical power, and introduce bias during normalization. This, in turn, may reduce the reliability and biological relevance of the results.

6. How is the quality of your data after trimming?

As discussed above in question 3, the paired reads showed poor quality in the sequence length distribution, while the R2 unpaired reads performed poorly across all quality metrics, making their overall quality worse. Thus, the untrimmed reads were better in quality than the trimmed ones. Results and more interpretation can be found [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly-after-trimming). 


7. What quality threshold did you choose for the leading/trailing/sliding window parameters, and why? 

 I followed the standard protocol in the Trimmomatic manual. Parameters are: ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3
TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36. The SLIDINGWINDOW trims reads by cutting when the average quality in a small window drops below a threshold, removing low-quality regions. The MINLEN sets the shortest length a read must have after trimming to be kept. If reads become too short, they’re discarded to avoid poor mapping or assembly. The parameters I used resulted in reads with very bad quality for unpaired ones and decreased quality for paired reads. I could maybe use SLIDINGWINDOW:4:20 MINLEN:30. So the original reads were better in quality then the trimmed ones. I tried assembling with both trimmed and untrimmed reads, could be found on the home page. However, Illumina assembly quality was not as good as the PacBio assembly, so the downstream analysis were performed on the latter one. 

_Genome and Metagenome Assembly_
 
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?

For assembly and read alignment, k-mers are small pieces of DNA/RNA that are in length k. For example 12-mer contains 12 bases. It is used as the smallest processing unit for finding overlaps between reads, building assembly graphs (like de Bruijn graphs), identifying repeats and correct sequencing errors. A small k-mer is more sensitive to sequencing errors, but it is computationally cheaper and can detect more overlaps between reads. However, it may produce misleading results in repetitive regions due to its lower specificity. In contrast, a large k-mer provides higher specificity, making it better at resolving repeats and generating more accurate overlaps. Large k-mers are more unique across the genome but require higher coverage and are computationally more demanding.

9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?

Read-correction aims to correct the raw PacBio and/or Nanopore long reads errors before the assembly by identifying the overlapping consensus sequence. In the step before read-correction, the Canu assembler computes overlaps. In read-correction step, low quality parts of the reads are replaced with consensus sequences computed in the previous step. After that, the read trimming task trims the reads by comparing them with the consensus sequences and deciding on the parts to trim/keep on the read so that only high quality parts will remain.


_Annotation_
 
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?

My results are : 

```
contigs: 10
bases: 3115044
CDS: 3093
rRNA: 18
tRNA: 70
tmRNA: 1
```

Result in the paper for Enterococcus faecium strain E745, complete genome assembly annotation (GenBank: CP014529– CP014535) is: 

```
contigs: 7
bases: 3.2 Mb
CP014529.1
CDS: 3076
rRNA: 18
tRNA: 71
tmRNA: 1

```

My results are extremely similar to the paper's results. However, I have 3 more contigs detected, and consequently a little increased CDS number. This is mostly because of a bit fragmented contigs found for plasmids. For example, contig3 and contig6 align to the same plasmid.

11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?

In my annotation, 1361 genes were labeled as "hypothetical protein," meaning their sequences are recognized as genes, but we don’t know what they do because no known function could be matched in databases. This is common when genes are new, unique to a specific strain, or just not well studied. To better understand these genes, I could use tools like InterProScan or EggNOG-mapper to look for conserved domains or distant similarities. BLASTp searches might also help find related proteins. If those don’t help, structure prediction tools like AlphaFold can give clues based on the shape of the protein.



_Homology search_

14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?  

E-value : How many times we expect to see a match by chance in a database of that size. Lower e-value is a better score. But for larger databases larger e-value is expected.

Bitscore : It's a value describing the quality of the alignment. It is independent of database size. Higher score is better. 

_Mapping_  

15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

mRNA reads may fail to map to chromosomal genes due to assembly errors, incomplete genome annotation, sequencing errors, reads from unannotated transcripts, or contamination (plasmids, rRNA). Multi-copy genes and repetitive regions can also cause ambiguous mapping. In eukaryotes, splicing introduces an additional challenge. Reads that have exon-intron boundaries require spliced aligners (STAR, HISAT2). This is less of an issue in prokaryotes, where genes are typically continuous since their genomes are more compact and intron free, making mapping simpler.

16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?

When mapping RNA-seq reads to the E. faecium genome assembly, some reads may fail to align due to incomplete or missing genome annotation, particularly for strain-specific genes or those with low expression levels. Since RNA-seq data represent expressed transcripts, while the assembly corresponds to genomic DNA, reads may originate from regions that are not annotated as genes or are poorly assembled. In eukaryotic organisms, reads can also fail to align because of splicing events, or simply because they derive from non-coding regions; however, these factors are not relevant for E. faecium, which is a prokaryote mostly lacking introns and splicing events. Additionally, sequencing errors, gaps in the assembly, or structural variations between the sample and the reference genome can further contribute to unmapped reads.

_Expression analyses_

17. What effect and implications does the p-value selection have on the expression results?

The p-value threshold determines which genes are considered significantly differentially expressed, and the chosen p-value cutoff directly affects the number of significant genes reported and how biologically meaningful the results are. A strict threshold (p < 0.01) reduces false positives but may miss true differences (false negatives). A looser threshold (p < 0.05 or p < 0.1) increases sensitivity but risks including false positives. DESeq2 performs multiple testing correction (to control false discovery) using the Benjamini-Hochberg method by default. The adjusted p-values (padj) reported reflect false discovery rate (FDR) control across all tested genes, thus they are more reliable. 


18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

q-value is the adjusted p value. As mentioned above, DESeq2 performs multiple testing correction (to control false discovery) using the Benjamini-Hochberg method by default. The adjusted p-values (padj) reported reflect false discovery rate (FDR) control across all tested genes. Thus they are more reliable and should be used to determine statistically significant results. 

19. What would you do to increase the statistical power of your expression analysis?

To increase the statistical power, I would add more biological replicates to reduce variability, make sure my samples are good quality, and apply proper normalization. I’d also filter out low expressed genes to avoid noise and design the experiment carefully to control for confounders. The samples should also be distributed in a balanced way. The sequencing depth of 190 is pretty high, so I assume that for the lowly expressed genes it is powerful to detect differential expression.
