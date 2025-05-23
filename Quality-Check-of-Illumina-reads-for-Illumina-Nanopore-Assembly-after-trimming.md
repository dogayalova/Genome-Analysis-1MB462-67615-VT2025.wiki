## METHODS 

```python
fastqc /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-IlluminaNanopore/Illumina-Trimming/*fastq.gz\
       --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-IlluminaNanopore/Illumina-PostFastQC
```

## RESULTS

Trimming did not improve the quality of the reads as they were already ideal. In contrast, nearly all of the paired reads had a warning for sequence length distribution as seen below.


<img src="https://github.com/user-attachments/assets/25b5a053-17f5-4620-8ebb-0a5fcc6f2b93" alt="Screenshot" width="500"/>   

_Figure 1._ R1 and R2 paired reads only show sequence length distribution warning. This indicates that many short reads were trimmed or discarded, resulting in a remaining set of reads that are more uniformly distributed around 90 bp in length.

Paired reads were otherwise fine in quality in terms of basic statistics, per base sequence quality, per tile sequence quality, per base sequence content, GC content, N content, duplication levels, overrepresented sequences and adapter content. But they didn't improve compared to the untrimmed versions. Thus, downstream analysis were done with both trimmed and untrimmed versions.

However, to observe how it looks like to have bad quality reads, I inspected R2 unpaired read quality.  the major warnings/errors were with the R2 unpaired reads, which showed a clear decline in quality, as illustrated below. Before trimming quality and the interpretation of these plots can be found [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly) for comparison.

<img src="https://github.com/user-attachments/assets/a6803379-3df3-44c9-88f6-9ead35c07ce6" alt="Screenshot" width="500"/>

_Figure 2._ Per tile sequence quality for R2 reads were low in quality, warning the tiles with mean Phred score more than 5 less than the mean for that base across all tiles. This is common for R2 reads since the flow tile problems or reagent wear can accumulate after R1 read processing. 

<img src="https://github.com/user-attachments/assets/b5d45c08-0d05-45c8-bdb8-5f15b619bcbd" alt="Screenshot" width="500"/>

_Figure 3._ Phred scores are inconsistent and low in quality, in accordance with per tile sequence quality. 

<img src="https://github.com/user-attachments/assets/183edf68-496d-4d27-ac05-205a5679f38a" alt="Screenshot" width="500"/>

_Figure 4._ Per base sequence content warning indicates difference between A and T, or G and C is greater than 10% in any position.

<img src="https://github.com/user-attachments/assets/a67b0da8-0929-4eb7-82f7-867f731a969d" alt="Screenshot" width="500"/>

_Figure 5._ Per sequence GC content shows an interesting sharp peak. This may be due to the overrepresented sequences or contamination.

<img src="https://github.com/user-attachments/assets/62cea568-8f9f-46ec-b360-81458c236770" alt="Screenshot" width="500"/>

_Figure 6._ There are many overrepresented sequences detected for R2 reads, further strengthening the idea that towards the ends R2 reads are poor in quality as expected. 





### DISCUSSION

The FastQC summary after trimming showed a combination of successes and new concerns. On the positive side, base-level quality was good, adapter content was good, and there were no ambiguous base calls (Per base N content). However, several modules returned warnings, most notably sequence length distribution, reflecting the uneven read lengths introduced by trimming.

For unpaired R2 reads, other modules like per tile sequence quality, per sequence GC content, overrepresented sequences, and per sequence quality scores flagged additional warnings/errors. This was somehow expected for R2 unpaired reads, since technically read quality tend to get worse towards the end. The quality probably became even worse when the trimming parameters—particularly MINLEN=36 and SLIDINGWINDOW:4:15 —were used which may have led to the loss of shorter but potentially valuable reads and introduced imbalances in sequence composition. However, read trimming did not improve overall read quality; instead, it resulted in a reduction of quality metrics. It should be noted that trimmed paired reads were used for the assembly. 

This analysis clearly illustrates the delicate balance between cleaning the data and preserving biological information. Trimming too much can compromise read depth and coverage, especially in hybrid assemblies where short reads play a key role in polishing.

To better assess the impact of trimming on assembly performance, I decided to perform both trimmed (with paired reads) and untrimmed assemblies. This will help identify which strategy yields the most complete and accurate genome reconstruction.
