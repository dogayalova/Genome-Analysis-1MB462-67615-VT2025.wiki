## Comparison of Trimmed vs. Untrimmed Reads
I performed a comparative analysis of both trimmed and untrimmed reads available in the Uppmax project folder for Serum samples. My assessment included:

1. Quality evaluation of untrimmed reads
2. Quality evaluation of pre-trimmed reads
3. Re-trimming of already trimmed reads with subsequent quality assessment



<img src="https://github.com/user-attachments/assets/7a122100-9666-4c7c-a2c5-3f12b7586f4b" width="500"/>
<img src="https://github.com/user-attachments/assets/a264b199-e30d-4c54-a099-547e1e12f531" width="500"/> 

The trimmed reads demonstrated superior quality metrics compared to untrimmed samples, particularly in:

* Per base sequence content
* Per sequence GC content distribution
* Adapter content elimination

These improvements are critical for downstream analysis reliability, as both GC content distribution and adapter contamination can significantly impact mapping accuracy and expression quantification.
Based on these comparisons, I proceeded with the pre-trimmed reads (trim_paired_ERR* files) for my analysis pipeline.


NOTE: The same pre-fastqc file was used the check quality of both untrimmed (ex:ERR1797969_pass_1_fastqc.html) and trimmed ones (ex:trim_paired_ERR1797971_pass_2.fastq.gz). The code in the github is set for untrimmed ones as it was the latest but could be changed to trimmed ones with the path change.


## PRE-QUALITY CHECK WITH FASTQC

### METHODS

```python
fastqc --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PreFastQC-RNA-seq_Serum \
/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/untrimmed/*

```

### RESULTS

<img src="https://github.com/user-attachments/assets/cab234ab-b59b-4df2-a85b-8f64bdc69d31" width="500"/>

<img src="https://github.com/user-attachments/assets/3655c532-6599-4bcb-9601-61b27023ae7c" width="500"/>

**Basic Statistics and Per Base Sequence Quality**    

All samples passed basic quality thresholds and concerning patterns were not detected that would impede downstream analysis.


<img src="https://github.com/user-attachments/assets/98cb7945-bc6b-46b5-82a9-006f624bccca" width="500"/>    

**Average Read Quality (Phred Scores)**  

Read consistently give high Phred scores averaging 38 which is excellent quality for reliable variant calling and expression quantification.


<img src="https://github.com/user-attachments/assets/61e39ea9-c553-48b9-bf4c-fb98f4f1d0ff" width="500"/>   

**Per Base N Content**  

The N content was 0 throughout all reads which indicates excellent sequencing quality with no ambiguous base calls.


<img src="https://github.com/user-attachments/assets/cb5c51a3-cc6c-4d05-ade4-737825d21bbf" width="500"/>   

**Adapter Content**  

There were no (just slightly) detectable adapter sequences which confirms effective adapter removal during pre-trimming.


The quality warnings were pretty much the same with BH samples.


<img src="https://github.com/user-attachments/assets/c520eae8-4f32-4243-b429-0f2bb0eb87d2" width="500"/> 
   
**Per tile sequence quality**  

For all reads, minor quality drop observed at positions 60-61, similar to BH samples.
This localized decrease is not severe enough to affect overall analysis.

<img src="https://github.com/user-attachments/assets/25ef7c51-638f-4ae2-93d2-effaeed425a7" width="500"/>  

**Per base sequence content**  

There were deviations from expected uniform distribution which were more pronounced in the second read of each pair.
However, this warning is common and expected in RNA-seq data due to:

* Random hexamer priming biases
* Library preparation protocols specific to RNA-seq

Thus, not considered problematic for downstream analysis.

<img src="https://github.com/user-attachments/assets/1eb8ec0c-87e6-41e0-ba7d-a6688e58eadf" width="500"/>

<img src="https://github.com/user-attachments/assets/b99ac87a-33b5-4246-91e0-68f2f70126e2" width="500"/>  

**Per sequence GC content**  

There were deviations from expected uniform distribution which were more pronounced in the second read of each pair.
The impact for downstream analysis could be mapping biases in regions with extreme GC content.

<img src="https://github.com/user-attachments/assets/3aa52fd9-021c-40e6-a0d1-a86499948059" width="500"/>  

**Sequence length distribution**  

Non-uniform distribution observed which was the expected behavior for RNA-seq due to transcript length variation.
However, it is not a quality concern for RNA-seq analysis.

<img src="https://github.com/user-attachments/assets/21af5070-54f8-43a4-a874-f21d824a8247" width="500"/>  

**Sequence duplication levels**  

Characteristic zigzag pattern observed which indicates presence of highly abundant transcripts.
This is common in RNA-seq data where certain genes are highly expressed and it is not indicative of low library complexity or technical issues.


<img src="https://github.com/user-attachments/assets/2477a451-d716-4606-9ce8-5ba6f0aac49b" width="500"/>  

**Overrepresented sequences**  

This is expected in RNA-seq where abundant transcripts (e.g., ribosomal RNA, highly expressed genes) naturally dominate.
It is not a primary quality concern that requires intervention.


It’s important to note that these flags are not critical errors like poor per base sequence quality, extreme GC bias, or adapter contamination. They should be interpreted as expected characteristics of RNA-seq data rather than red flags. If the quality doesn’t significantly improve after trimming, the original reads are still suitable for downstream analyses.


## TRIMMING WITH TRIMMOMATIC

* The trimming parameters for BH reads were as follows:
```python
    ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50

```

## POST-QUALITY CHECK WITH FASTQC

### METHODS

```python

fastqc --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PostFastQC-RNA-seq_Serum \
/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/Serum-Trimmed/*
```

### RESULTS

All results are available at the [code](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/tree/main/results/RNA) section. 

The [Post-FastQC Report for Serum Sample](https://dogayalova.github.io/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PostFastQC-RNA-seq_Serum/trim_paired_ERR1797969_pass_1_v2_fastqc.html)
 were nearly identical to pre-trimming metrics, suggesting:

* The original reads were already of high quality
* Minimal/no adapter contamination was present in the raw data
* Read length distribution (100bp) remained consistent before and after trimming
* The MINLEN:50 parameter had no effect as no reads fell below this threshold

### Conclusion and Next Steps

* The pre-trimmed reads (trim_paired_ERR1797970 and related files) located in /proj/uppmax2025-3-3 demonstrate sufficient quality for reliable downstream analysis.
* The quality warnings observed are characteristic of RNA-seq data rather than indicators of technical problems, and do not require additional quality control interventions.
* I will proceed with the analysis pipeline using these pre-trimmed reads, as they represent the optimal balance of data quality and retention.