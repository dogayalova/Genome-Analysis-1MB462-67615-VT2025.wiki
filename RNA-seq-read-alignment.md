- For both BH and Serum, original reads found on /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH were mapped to the contigs file. In the script, SAM files were also converted to BAM files and sorted. 
- The quality of the BAM files were inspected with the following commands:

```python
$ samtools flagstat ERR1797969_mapped.sorted.bam

"25321684 + 0 in total (QC-passed reads + QC-failed reads)
25291754 + 0 primary
0 + 0 secondary
29930 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
24884420 + 0 mapped (98.27% : N/A)
24854490 + 0 primary mapped (98.27% : N/A)
25291754 + 0 paired in sequencing
12645877 + 0 read1
12645877 + 0 read2
24303554 + 0 properly paired (96.09% : N/A)
24853032 + 0 with itself and mate mapped
1458 + 0 singletons (0.01% : N/A)
5060 + 0 with mate mapped to a different chr
2068 + 0 with mate mapped to a different chr (mapQ>=5)


```
```python
ERR1797969_mapped.sorted.bam : 25670893 + 0 primary mapped (98.20% : N/A)
ERR1797970_mapped.sorted.bam : 28887560 + 0 primary mapped (98.31% : N/A)
ERR1797971_mapped.sorted.bam : 27583078 + 0 primary mapped (98.24% : N/A)
ERR1797972_mapped.sorted.bam : 27116979 + 0 primary mapped (98.56% : N/A)
ERR1797973_mapped.sorted.bam : 27018958 + 0 primary mapped (98.63% : N/A)
ERR1797974_mapped.sorted.bam : 24482454 + 0 primary mapped (98.61% : N/A)
```

- As can be seen, there are no duplicates present. Also, 98.27% of the reads were map which is a good percentage. Moreover, many reads were mapped onto a single contig, which in this case is the largest genome (not plasmid), contig 1. 


- Across all six RNA-seq samples of BH and Serum, the primary mapping rates are very high, ranging from 98.20% to 98.63%. This indicates that over 98% of reads map back to the assembled genome. The reasons for this good result could be:
- Genome assembly is highly complete and accurate
- I used the original reads found on /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data since post-trimming quality showed no significant change. It indicated that reads are relatively good in quality.
- Also this might be an indicator that the RNA-seq samples and the reference genome belong to the same strain.
- Low contamination or off-target expression.


There is a pattern in the above data that first 3 samples (Serum) have similar percentage around 98.20 while last 3 samples (BH) have a higher similar percentage of around 98.61. This indicates the very expected outcome of gene expression differences in different conditions. There are possibly some genes that are more expressed in BH medium while they are silent in Serum medium. In addition, this difference could be due to a technical aspect. While GC content of BH samples look good, the FastQC report of Serum samples show a deviation from the theoretical GC content, which might result in low coverage.   

![image](https://github.com/user-attachments/assets/4f73829f-d2d5-43bf-a84d-a09d7b8ed18e)

