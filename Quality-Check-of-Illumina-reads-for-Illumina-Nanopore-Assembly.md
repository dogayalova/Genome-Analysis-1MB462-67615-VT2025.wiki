## METHODS  
Before proceeding with hybrid assembly, I performed a quality check on the raw Illumina reads using FastQC. 

```python
fastqc /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/*\
       --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-IlluminaNanopore/Illumina-PreFastQC
```

## RESULTS
For E745-1.L500_SZAXPI015146-56_1_clean.fq.gz, the FastQC report (HTML format) is available [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html).  

Below are selected screenshots from the report. Both reads 1 and 2 showed the same quality, except for the per base sequence quality for R2.

The results are evaluated with the ideal reports and interpretations found on the [manual](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

<img src="https://github.com/user-attachments/assets/c08dbaa1-0fd3-4498-948d-8db6f82588f1" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

**Basic statistics:**   
Good in quality, regarding the GC content and no sequences were flagged as poor quality. 

<img src="https://github.com/user-attachments/assets/fc1773e9-4caa-4363-a632-43fdff5ab008" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

<img src="https://github.com/user-attachments/assets/3abcf71d-79c7-4d6d-80c2-f2d3c0e9a06e" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

**Per base sequence quality:**  
It is better in read 1 while it gets lower in quality towards the end of the read 2. However, read 2 generally shows lower quality towards the end because it is sequenced after Read 1. As the sequencing run progresses, the overall accuracy can decrease due to signal decay and reagent wear, leading to reduced quality in the second read.



<img src="https://github.com/user-attachments/assets/ea265c39-8249-4837-ad1e-a8b8a31b9a11" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

**Per tile sequence quality:**  
The overall quality is excellent. It shows Phred quality scores by flowcell tile. Tiles with lower quality than average are shown in warm colors, while good tiles appear blue. The module warns if any tile’s mean Phred score is significantly lower than the overall average.


<img src="https://github.com/user-attachments/assets/6d941649-0639-4da3-8b4f-45588dd4f4e7" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

**Phred Score:**  
Very good score with the value of 38. It is suitable for downstream analysis. ([source](https://doi.org/10.1016/B978-0-12-816548-5.00004-6))


<img src="https://github.com/user-attachments/assets/0ba1880b-5a78-49dd-b7a5-3d1864ebf2d9" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>

**Per base sequence content:**   
A-T and G-C contents align perfectly in a straight line, with no deviations. It also indicates no overrepresented sequences. This module will fail if the difference between A and T, or G and C is greater than 20% in any position.


<img src="https://github.com/user-attachments/assets/554fb309-caa4-4775-90f6-a48797491d8f" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
   
**Per base GC content:**   
GC content is perfectly around 39 as expected for E.faecium ([source]([10.1186/1471-2180-12-135](https://doi.org/10.1186/1471-2180-12-135))).


<img src="https://github.com/user-attachments/assets/22931232-e8b1-4c44-90cb-bd020770b5a4" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
   
**Per base N content:**   
There is no base calls with insufficient confidence, thus no substitutions to N.


<img src="https://github.com/user-attachments/assets/7986e094-81b4-4fc8-9268-7941f9d3c0db" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
   
**Sequence length distribution:**   
Nearly all sequences are around 90 bp long. It would give an error/warning if there were with zero length.

<img src="https://github.com/user-attachments/assets/d2ad09ac-f419-41dc-affd-04129c8c8f05" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
   
**Sequence duplication level:**   
The low level of duplication indicates a very high level of coverage of the target sequence. There would be a warning if non-unique sequences make up more than 20% of the total. Thus, the quality is confirmed.


<img src="https://github.com/user-attachments/assets/68b8554c-6a0e-40a0-8fe1-3f092435a023" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
   
**Overrepresented sequences:**   
The absence of overrepresented sequences suggests that the sequencing library is diverse and free from technical biases such as adapter contamination or PCR duplicates, which is favorable for uniform assembly coverage.

<img src="https://github.com/user-attachments/assets/89312a3b-28bf-4e71-8ab5-cd53c9d8384c" alt="Screenshot 2025-04-07 at 21 54 46" width="500"/>
  
**Adapter content:**   
Indicates that the adapters were removed successfully from the reads and it is ready for downstream analysis. 


## DISCUSSION

The raw Illumina reads display excellent quality. Only problem could be the drop in quality toward the ends, particularly at the second pairs of reads, such as in E745-1.L500_SZAXPI015146-56_2_clean.fq.gz. This decline is a well-known characteristic of Illumina sequencing and, if left uncorrected, can increase the likelihood of sequencing errors that negatively impact downstream processes such as genome assembly and variant calling.

Trimming these low-quality ends is a common strategy to improve data reliability, but it comes with a trade-off. Excessive trimming can shorten the reads too much, potentially leading to the loss of valuable information. 

In the context of hybrid assemblies, where high-accuracy short reads (Illumina) are used to correct long-read (Nanopore) errors, maintaining a balance between quality and read length is crucial. Over-trimming could reduce the effectiveness of the polishing step, while under-trimming could propagate sequencing errors into the final assembly.

To account for this and since the read qualities are already ideal, I decided to perform assemblies using both trimmed and untrimmed Illumina reads, in combination with Nanopore data. This comparative approach allows for a better evaluation of how trimming impacts the overall assembly quality and ensures that the most reliable assembly outcome is achieved.

