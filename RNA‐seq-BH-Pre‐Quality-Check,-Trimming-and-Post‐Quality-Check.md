## PRE-QUALITY CHECK WITH FASTQC

### METHODS

```python

fastqc --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/RNA/PreFastQC-RNA-seq_BH \
/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/*
```

### RESULTS

All BH samples (ERR1797974, ERR1797973, and ERR1797972) showed consistent warnings/flags in FastQC reports:


<img src="https://github.com/user-attachments/assets/828f1f30-4a52-4c93-8d1f-1ac5e82d08ba" alt="Screenshot" width="500"/>

**Per tile sequence quality:**  
A minor drop in quality is observed between base positions 61–66. Aside from that, the overall quality is excellent.


<img src="https://github.com/user-attachments/assets/8ed3165a-77cc-4bfa-9879-1ba23a3d5854" alt="Screenshot" width="500"/>

**Per base sequence content:**  
This error is more prominent in all second pair of paired reads. This consistently fails for RNA-seq datasets so it was expected. The initial 10–12 bases originate from ‘random’ hexamer priming during library preparation. However, this priming isn’t truly random, often causing biased enrichment of certain nucleotides at the beginning. 


<img src="https://github.com/user-attachments/assets/a682cf97-4d9a-435a-8eb6-967f52329469" alt="Screenshot" width="500"/>

**Sequence length distribution:**  
There’s a sharp peak at exactly 100 bp. Ideally, a gradual rise peaking with a slight decline afterwards is expected which shows a mixture of long and a bit shorter reads. A sharp spike indicates that nearly all the reads are the same length and may suggest aggressive length filtering or trimming during preprocessing.


<img src="https://github.com/user-attachments/assets/c1c0be09-746f-41f6-9efc-36c840e7acdc" alt="Screenshot" width="500"/>

**Sequence duplication levels:**  
Ideally, RNA-seq data should show low duplication, but high duplication in this context is not necessarily bad. It may be reflecting highly expressed transcripts being sequenced repeatedly. The zigzag pattern near the end may look concerning, but it’s expected for RNA-seq.


<img src="https://github.com/user-attachments/assets/c8750d48-af8b-4d1c-b012-38c87012f53f" alt="Screenshot" width="500"/>

**Overrepresented sequences:**  
This warning is also a typical outcome for RNA-seq data, for the same reason that abundant transcripts dominate the library.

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
The quality check results after trimming were nearly identical to the pre-trimming FastQC results and one example can be seen [here](). This outcome is expected, as the Sequence Length Distribution plot in the FastQC report shows that all reads already start at 100 bp and I set MINLEN:50. This indicates that the raw reads were likely clean, adapter-free, and of full length to begin with, meaning the trimming step didn’t have much to remove. As a result, trimming had no effect—since no reads were shorter than that threshold after trimming. To be more restrict, I could set MINLEN:100 to get rid of the even slight poor quality reads; however, this would result in loss of information and not the optimal approach here. 

Downstream analysis will be performed with the untrimmed reads.