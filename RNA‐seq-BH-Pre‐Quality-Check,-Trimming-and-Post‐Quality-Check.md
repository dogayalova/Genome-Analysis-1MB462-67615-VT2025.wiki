## PRE-QUALITY CHECK WITH FASTQC

### METHODS

```python

fastqc --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PreFastQC-RNA-seq_BH \
/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/*
```

### RESULTS

All BH samples (ERR1797974, ERR1797973, and ERR1797972) showed consistent warnings/flags in FastQC reports:

<img width="500" alt="Screenshot 2025-05-23 at 10 54 24" src="https://github.com/user-attachments/assets/b59aa8bd-a775-4a85-b7f1-0852fd3ba1c6" />

<img width="500" alt="Screenshot 2025-05-23 at 10 54 38" src="https://github.com/user-attachments/assets/fc1c4d1a-8c14-4ab8-bd1e-7bd340cb2ac7" />


**Basic Statistics and Per Base Sequence Quality**

All samples passed basic quality thresholds and concerning patterns were not detected that would impede downstream analysis.

<img src="https://github.com/user-attachments/assets/828f1f30-4a52-4c93-8d1f-1ac5e82d08ba" alt="Screenshot" width="500"/>

**Per tile sequence quality:**  
A minor drop in quality is observed between base positions 61–66. Aside from that, the overall quality is excellent.

<img width="500" alt="Screenshot 2025-05-23 at 10 56 37" src="https://github.com/user-attachments/assets/3ecf8d04-ce42-4670-b006-fec600c7bef5" />

**Average Read Quality (Phred Scores)**

Read consistently give high Phred scores averaging 38 which is excellent quality for reliable variant calling and expression quantification.

<img width="500" alt="Screenshot 2025-05-23 at 10 57 54" src="https://github.com/user-attachments/assets/c8b773c7-d10d-46ed-a540-8fe109e44e28" />

**Per sequence GC content**

It is nearly the same with the theoretical distribution, suitable for downstream analysis. 

<img src="https://github.com/user-attachments/assets/8ed3165a-77cc-4bfa-9879-1ba23a3d5854" alt="Screenshot" width="500"/>

**Per base sequence content:**  
This error is more prominent in all second pair of paired reads. This consistently fails for RNA-seq datasets so it was expected. The initial 10–12 bases originate from ‘random’ hexamer priming during library preparation. However, this priming isn’t truly random, often causing biased enrichment of certain nucleotides at the beginning. 

<img width="500" alt="Screenshot 2025-05-23 at 10 59 48" src="https://github.com/user-attachments/assets/b4bc88fb-da0d-4daa-b906-ced0efeac6f5" />

**Per base N content:** 
The N content was 0 throughout all reads which indicates excellent sequencing quality with no ambiguous base calls.



<img src="https://github.com/user-attachments/assets/a682cf97-4d9a-435a-8eb6-967f52329469" alt="Screenshot" width="500"/>

**Sequence length distribution:**  
There’s a sharp peak at exactly 100 bp. Ideally, a gradual rise peaking with a slight decline afterwards is expected which shows a mixture of long and a bit shorter reads. A sharp spike indicates that nearly all the reads are the same length and may suggest aggressive length filtering or trimming during preprocessing.


<img src="https://github.com/user-attachments/assets/c1c0be09-746f-41f6-9efc-36c840e7acdc" alt="Screenshot" width="500"/>

**Sequence duplication levels:**  
Ideally, RNA-seq data should show low duplication, but high duplication in this context is not necessarily bad. It may be reflecting highly expressed transcripts being sequenced repeatedly. The zigzag pattern near the end may look concerning, but it’s expected for RNA-seq.


<img src="https://github.com/user-attachments/assets/c8750d48-af8b-4d1c-b012-38c87012f53f" alt="Screenshot" width="500"/>

**Overrepresented sequences:**  
This warning is also a typical outcome for RNA-seq data, for the same reason that abundant transcripts dominate the library.

<img width="500" alt="Screenshot 2025-05-23 at 11 00 46" src="https://github.com/user-attachments/assets/bbc5acd8-5e72-4931-8f23-ff36c008f5bf" />

**Adapter Content**

There were no (just slightly) detectable adapter sequences which confirms effective adapter removal during pre-trimming.

It’s important to note that these flags are not critical errors like poor per base sequence quality, extreme GC bias, or adapter contamination. They should be interpreted as expected characteristics of RNA-seq data rather than red flags. If the quality doesn’t significantly improve after trimming, the original reads are still suitable for downstream analyses.

## TRIMMING WITH TRIMMOMATIC

- The trimming parameters for BH reads were as follows: 
```python
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50
```

## POST-QUALITY CHECK WITH FASTQC

### METHODS

```python
fastqc --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PostFastQC-RNA-seq_BH \
/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/BH-Trimmed/*
```

### RESULTS

All results are available at the [code](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/tree/main/results/RNA) section. 

The quality check results after trimming were nearly identical to the pre-trimming FastQC results and one example can be seen [here](https://dogayalova.github.io/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PostFastQC-RNA-seq_BH/trim_paired_ERR1797972_pass_1_v2_fastqc.html). This outcome is expected, as the Sequence Length Distribution plot in the FastQC report shows that all reads already start at 100 bp and I set MINLEN:50. This indicates that the raw reads were likely clean, adapter-free, and of full length to begin with, meaning the trimming step didn’t have much to remove. As a result, trimming had no effect—since no reads were shorter than that threshold after trimming. To be more restrict, I could set MINLEN:100 to get rid of the even slight poor quality reads; however, this would result in loss of information and not the optimal approach here. 

Downstream analysis will be performed with the untrimmed reads.