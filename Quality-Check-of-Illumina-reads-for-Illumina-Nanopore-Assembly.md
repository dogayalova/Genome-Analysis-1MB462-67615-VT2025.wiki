### Quality Control of Illumina Reads Before Trimming
Before proceeding with hybrid assembly, I performed a quality check on the raw Illumina reads using FastQC. 


### Results
For E745-1.L500_SZAXPI015146-56_1_clean.fq.gz, the FastQC report (HTML format) is available [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html).
Below are selected screenshots from the report.


### Interpretation
The raw Illumina reads display generally good quality, with most base positions falling within acceptable Phred score ranges—especially in the early portions of the reads. However, there is a noticeable drop in quality toward the ends, particularly in the file E745-1.L500_SZAXPI015146-56_2_clean.fq.gz. This decline is a well-known characteristic of Illumina sequencing and, if left uncorrected, can increase the likelihood of sequencing errors that negatively impact downstream processes such as genome assembly and variant calling.

Trimming these low-quality ends is a common strategy to improve data reliability, but it comes with a trade-off: excessive trimming can shorten the reads too much, potentially leading to the loss of valuable information—especially in regions with already limited coverage.

In the context of hybrid assemblies, where high-accuracy short reads are used to correct long-read errors, maintaining a balance between quality and read length is crucial. Over-trimming could reduce the effectiveness of the polishing step, while under-trimming could propagate sequencing errors into the final assembly.

To account for this, I decided to perform assemblies using both trimmed and untrimmed Illumina reads, in combination with Nanopore data. This comparative approach allows for a better evaluation of how trimming impacts the overall assembly quality and ensures that the most reliable assembly outcome is achieved.


![Screenshot 2025-04-07 at 21 54 46](https://github.com/user-attachments/assets/c08dbaa1-0fd3-4498-948d-8db6f82588f1)
![Screenshot 2025-04-07 at 21 54 57](https://github.com/user-attachments/assets/fc1773e9-4caa-4363-a632-43fdff5ab008)
![Screenshot 2025-04-07 at 21 55 32](https://github.com/user-attachments/assets/ea265c39-8249-4837-ad1e-a8b8a31b9a11)
![Screenshot 2025-04-07 at 21 55 46](https://github.com/user-attachments/assets/6d941649-0639-4da3-8b4f-45588dd4f4e7)
![Screenshot 2025-04-07 at 21 56 06](https://github.com/user-attachments/assets/0ba1880b-5a78-49dd-b7a5-3d1864ebf2d9)
![Screenshot 2025-04-07 at 21 56 22](https://github.com/user-attachments/assets/554fb309-caa4-4775-90f6-a48797491d8f)
![Screenshot 2025-04-07 at 21 56 33](https://github.com/user-attachments/assets/22931232-e8b1-4c44-90cb-bd020770b5a4)
![Screenshot 2025-04-07 at 21 56 50](https://github.com/user-attachments/assets/7986e094-81b4-4fc8-9268-7941f9d3c0db)
![Screenshot 2025-04-07 at 21 57 04](https://github.com/user-attachments/assets/d2ad09ac-f419-41dc-affd-04129c8c8f05)
![Screenshot 2025-04-07 at 21 57 16](https://github.com/user-attachments/assets/68b8554c-6a0e-40a0-8fe1-3f092435a023)
![Screenshot 2025-04-07 at 21 57 28](https://github.com/user-attachments/assets/89312a3b-28bf-4e71-8ab5-cd53c9d8384c)


