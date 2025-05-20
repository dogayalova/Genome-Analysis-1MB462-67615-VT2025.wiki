_Reads quality control_

1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?  

It is a file format that stores the sequence information, as well as its quality score. It starts with a “@” and continues with the identifier of the sequence in the first line (header line). There might or might not be a description following the identifier. Next line has the sequence indicated with nucleotides (ex: A,C,G,T) (sequence line). The line after that only has a “+” (separator line).  Last line, there is the quality of the data with ASCII characters for each base (quality score line). It is based on the Phred quality score, which gives the probability of an error in each of the base calls. The paired reads are identified with the same identifier in the first line. However, this identifier also contains “/1” and /2” or “.1” and “.2” for each pair. Having "1:N:0" or "2:N:0" in the header line is also an alternative.  

2. What is read preprocessing?  

It is cleaning and preparing the raw sequence data before analysis. Involves the steps of quality check and trimming.

3. What parameters are of interest when looking into read quality?  

Per base sequence quality, per sequence quality, per base N content, adapter content, per tile sequence quality, per base sequence content, per sequence GC content, sequence length distribution, sequence duplication levels, overrepresented sequences.

_Genome and Metagenome Assembly_

4. What does it mean to assemble genomic reads and what should the output be?  

It means to reconstruct the genome from smaller readers by adding the overlapping regions of the reads together to create longer sequences. The output should be firstly contigs and scaffolds, and ideally the whole genome in the end. 

5. What information can you get from the plots and reports given by the assembler (if you get any)?

From PacBio Assembly report: Histogram of raw reads, [CORRECTION/READS], [CORRECTION/MERS], [CORRECTION/LAYOUT], [TRIMMING/READS], Histogram of corrected reads, [TRIMMING/MERS], [TRIMMING/TRIMMING], [TRIMMING/SPLITTING], [UNITIGGING/READS], Histogram of corrected-trimmed reads, [UNITIGGING/MERS], [UNITIGGING/OVERLAPS], [UNITIGGING/ADJUSTMENT], [UNITIGGING/ERROR RATES], [UNITIGGING/CONTIGS], [UNITIGGING/CONSENSUS]. As a summary, it gives information about the assembly quality, including contig stats, read coverage, read correction/trimming efficiency, and how reads were assembled into contigs.

6. What intermediate steps generate informative output about the assembly?

During genome assembly with Canu, intermediate steps that generate informative outputs include read correction, read trimming, and unitigging. Canu produces several important files during the assembly process that provide informative outputs. These include correctedReads.fasta.gz (corrected reads), trimmedReads.fasta.gz (trimmed high-quality reads), contigs.fasta (final assembled contigs), and unassembled.fasta (reads that didn’t assemble). There are also layout files like contigs.layout.tigInfo and contigs.layout.readToTig, which describe how reads are organized into contigs. Additionally, log files (canu.out, canu.err) and a detailed report file help track the assembly progress and quality at each stage.

7. How many contigs do you expect? How many do you obtain?

In the paper, they found 15 contigs including one contig covering the entire 2.77 Mbp chromosome. They obtained this result by using PacBio reads with Celera assembler, polished with Illumina reads using BWA with default parameters for indexing and BWA MEM algorithm with-M option. I obtained 10 contigs including the large contig covering the entire chromosome. I used Canu with PacBio reads, but haven't performed the polishing step. Also, in the script, I didn't specify the tag for circularized genome. 


8. What are “contigs”, “unitigs” and “scaffolds”?  

Contigs are contigous sequences made up from overlapping reads. Unitigs are unique contigs that is made from perfectly overlapping reads. Scaffolds are larger sequences that is made from merging contigs, which might have gaps. 

9. Do you expect the same result between different assemblers, for the same data?  

No. Different assemblers have different algorithms, different error corrections, and different methods of reading. Thus, I expect that different contigs will be produced with different length and amount. While the overall assembly may be similar, the details are unlikely to be perfectly identical.

10. What does it mean that coverage of a genome is 98% at depth of 40X? 

It means that 98% of the genome was assembled with each nucleotide in the sequence was covered by 40 reads on average.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?  

Yes, such as N, R, Y, S, W, K, M, B, D, H, and V. They mean that those positions are nucleotide-wise uncertain positions. However, different letters indicate different possibilities of bases even if its unknown, such as N for any base and R for purine. 

_Assembly evaluation_. 

12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.  

1-BUSCO (Benchmarking Universal Single-Copy Orthologs). It checks for the single copy genes that are conserved in related species.
2-Number of contigs. If you are expecting one long contig (ex:DNA) or many short contigs (ex:RNA), it provides the first impression if that condition is met.
3-N50. It evaluates if the assembly is too fragmented or long enough. The N50 names comes from the technique that the ordered (short to long) fragments are add up until half of the genome size is reached. 

13. How does your assembly compare with the reference assembly? What could have caused the differences?  

According to the [MUMmer dot plot results](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Pacbio-Assembly-Synteny-with-MUMmer-Dotplot), several diagonal lines indicate exact matches between the assemblies. Although there are inverted regions, the overall order of the regions are conserved, but just flipped in direction. They identified 15 contigs and among them 6 plasmids while I had 10 contigs. However, the largest contig and the same plasmids are present in my assembly, and the overall [quality scores](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/PacBio-Assembly-Quality-Control) are high. Small differences observed may be due to errors in GC-rich regions, repetitive sequences, and differences of the Canu - Celera assembly algorithms. 

14. Do you think your assembly is better/worse than the public one?

Public one:    

<img width="663" alt="Screenshot 2025-05-16 at 17 49 43" src="https://github.com/user-attachments/assets/601905b9-c553-4541-8def-3c0e98b164f9" />

My results:

```python
[doya3905@rackham3 Canu-Assembly]$ grep ">" E745.contigs.fasta 
>tig00000001 len=2762476 reads=10775 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-2762476
>tig00000002 len=199383 reads=580 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-199383
>tig00000003 len=22773 reads=36 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-22773
>tig00000004 len=14735 reads=7 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-14735
>tig00000005 len=40014 reads=124 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=5972-38394
>tig00000006 len=15014 reads=14 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no trim=0-15014
>tig00000007 len=16045 reads=9 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2415-13170
>tig00000008 len=15429 reads=21 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=3410-12727
>tig00000009 len=24949 reads=28 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-24949
>tig00000012 len=4226 reads=6 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-4226
```

Regarding the [quality](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/PacBio-Assembly-Quality-Control), the assembly can be considered good. The largest contig, covering the 2.7 Mbp chromosome, is present in both my results and the original paper. However, the absence of polishing with short reads may have affected the assembly’s completeness and accuracy regarding the plasmids. While I successfully identified the [plasmids](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Plasmid-Identification), there were discrepancies in plasmid contig lengths between my assembly and theirs. This is because some contigs align to the same plasmids and the sum of the lengths are closer values to the ones in the paper. For example, tig2 and tig4 align to CP014530.1 while tig3 and tig6 align to CP014534.1. 

<br class="Apple-interchange-newline">


_Annotation_

18. What is the difference between structural and functional annotation?  

Structural annotation focuses on identifying and mapping the physical elements of the genome, such as genes, exons, introns, start and stop codons, and regulatory regions. Functional annotation aims to define the function, biological processes and pathways of the structural elements in the genome. 

19. What types of features are detected by the software? Would you trust the prediction of some features over others and why?  

```
organism: Enterococcus faecium strain 
contigs: 10
bases: 3115044
CDS: 3093
rRNA: 18
tRNA: 70
tmRNA: 1
```

Generally, predictions for rRNA and tRNA genes tend to be very reliable because these regions are highly conserved and have distinct sequence patterns. CDS predictions can be more variable since they depend on gene models (Prokka uses Prodigal as its default gene prediction tool, which applies an ab initio gene model) and homology, and sometimes small or novel genes might be missed or wrongly predicted. So, I would trust rRNA and tRNA predictions more confidently, while CDS predictions may need further validation. However, Prodigal is trained on general prokaryotic gene models, which are quite accurate for bacteria like Enterococcus faecium. But still, it might miss very short genes or ones with unusual structures.

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Because eukaryotic genomes are more complex with introns, exons, regulatory regions and low gene density in their genomes. Also, events like alternative splicing and post translational modifications make the prediction harder since they don't only depend on the genome. 

21. How can you evaluate the quality of the obtained functional annotation?  

We can evaluate the annotation by comparing results with databases like UniProt or Pfam. Tools such as BUSCO calculates conserved single-copy genes (orthologs) to assess the completeness and accuracy of the annotation. A low number of hypothetical proteins usually indicates a high-quality annotation.

_Homology search_

22. What available variants of Blast+ are out there and what type of query/database do they use?  

blastn – Compares nucleotide query to a nucleotide database. Used for aligning DNA sequences.

blastp – Compares a protein query to a protein database. Used for identifying protein homologs.

blastx – Translates a nucleotide query into all possible protein reading frames and compares it to a protein database. Used for finding protein-coding regions in unknown DNA.

tblastn – Compares a protein query to a translated nucleotide database. Used for identifying genes in nucleotide sequences using known proteins.

tblastx – Translates both the nucleotide query and nucleotide database into proteins in all six frames and compares them. It’s the slowest but very sensitive.


23. How relevant is the output format that you choose?  

-outfmt 6 (Format 6) is a tabular format with no headers. It is convenient for parsing and downstream analysis, while also not wasting the disc space. Thus, using -outfmt 6 in a homology search is ideal because it provides all the key statistics such as percent identity, alignment length, e-value, and bitscore in a clean, tab-delimited format. 

_Mapping_

25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?  

SAM files contain information about reads mapped to a reference genome. For each read, they include details such as the read name, flag (which encodes information about pairing, mapping status, strand, etc.), reference name and position, mapping quality, CIGAR string (which indicates matches, mismatches, and gaps in the alignment), mate information (for paired-end reads), sequence, and quality score. Because this data is stored in plain text, SAM files can become very large. BAM stores the exact same information in binary system. So it is more convenient and practical to process BAM format compared to SAM. 

26. What percentage of your reads map back to your contigs? Why do you think that is? 

```python
ERR1797969_mapped.sorted.bam : 25670893 + 0 primary mapped (98.20% : N/A)
ERR1797970_mapped.sorted.bam : 28887560 + 0 primary mapped (98.31% : N/A)
ERR1797971_mapped.sorted.bam : 27583078 + 0 primary mapped (98.24% : N/A)
ERR1797972_mapped.sorted.bam : 27116979 + 0 primary mapped (98.56% : N/A)
ERR1797973_mapped.sorted.bam : 27018958 + 0 primary mapped (98.63% : N/A)
ERR1797974_mapped.sorted.bam : 24482454 + 0 primary mapped (98.61% : N/A)
```
Across all six RNA-seq samples of BH and Serum, the primary mapping rates are very high, ranging from 98.20% to 98.63%. This indicates that over 98% of reads map back to the assembled genome. The reasons for this good result could be:
- Genome assembly is highly complete and accurate.
- I used the original reads found on /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data since post-trimming quality showed no significant change. It indicated that reads are relatively good in quality.
- Also this might be an indicator that the RNA-seq samples and the reference genome belong to the same strain.
- Low contamination or off-target expression.

27. What do you interpret from your read coverage differences across the genome?  

The overall read coverage across the genome is quite consistent between the two conditions (Serum and BHI), with mapping percentages all around 98%, indicating high-quality and reliable alignments. The total number of mapped reads per sample is also fairly balanced, though there is some variation—Serum samples (ERR1797969–71) range from ~25–29 million reads, and BHI samples (ERR1797972–74) from ~24–27 million. These differences are relatively small and likely reflect technical variation such as slight differences in library size or sequencing depth. In addition, GC content of BH samples look good while the FastQC report of Serum samples show a deviation from the theoretical GC content, which might result in low coverage.   


28. Do you see big differences between replicates?  

No, there are no big differences between replicates. 

_Read counting_ 

30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?  

![image](https://github.com/user-attachments/assets/c7be434c-c9c4-4ded-8d53-5750bf4ceb39)
The distribution of read counts per gene is highly skewed, with most genes showing low to moderate expression and a few genes, such as tuf2, exhibiting extremely high expression levels. Based on this, we can consider genes with ≥10 reads as being expressed at a minimal level. Most genes in the dataset are expressed to some degree, indicating overall transcriptome coverage is good. In addition, the number of reads with no feature detection were relatively low (around 4198810). However, it is difficult to give a certain number for counts that would indicate a gene is expressed. Additionally, the use of tufA as a housekeeping control in the paper provides a biological benchmark for strong expression. tuf2, a housekeeping gene, showed the highest read count among all genes, which is expected due to its essential role in translation and consistent expression across all conditions. This also confirms the biological validity of the RNA-seq data.

_Expression analyses_ 

31. If your expression results differ from those in the published article, why could it be?  

In my RNA-seq analysis, I found that all pur genes were highly upregulated in the Serum condition, which is consistent with findings from the original study. Additionally, I detected the manZ_3, manY_2, and ptsL genes in my dataset; however, these did not show high expression levels.There are several possible reasons for this difference. Firstly, I did not use exactly the same tools, parameters, or pipeline as the reference study. Even minor differences at each step such as read trimming, assembly, mapping, or expression quantification can accumulate and lead to changes in the final results. These technical variations may explain the differences in expression levels observed for certain genes.

32. How do the different samples and replicates cluster together?  

For both the volcano plot and the MA plot, upregulated ones are above 0 while downregulated ones are below 0 for log2FoldChange. This implicates the expression differences of genes under BH and Serum conditions. 

33. How did you sort your differential expression results? Why?  

I sorted them primarily according to their log2FoldChange value but also checked their padj value. The log2FoldChange value indicates the expression pattern quantitatively, higher the value higher the expression. On the other hand, padj value gives the most statistically significant genes and makes sure that the data point is not noise.

34. Do you need a normalization step? What would you normalize against? Does DESeq do it?  

Yes, I need a normalization step to address biases from total number of reads per sample and gene length. DESeq2 automatically normalizes based on the geometric mean of each gene across all samples (it assumes most genes are not differentially expressed).
