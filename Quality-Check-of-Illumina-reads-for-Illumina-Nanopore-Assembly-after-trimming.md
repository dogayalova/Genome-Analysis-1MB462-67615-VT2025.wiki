### Quality Check After Trimming

After trimming the Illumina reads, there was a clear improvement in per-base quality scores. However, FastQC reports revealed a mixed outcome across other quality metrics. Below are visual overviews of the trimmed read files:

For E745_R1_paired.fastq.gz:  

<img width="278" alt="Screenshot 2025-04-08 at 14 13 50" src="https://github.com/user-attachments/assets/0583d6cf-8684-4650-ab0e-5bb12b10b0b8" />

For E745_R1_unpaired.fastq.gz:  

<img width="282" alt="Screenshot 2025-04-08 at 14 14 14" src="https://github.com/user-attachments/assets/004512e5-7823-4a3f-b622-d90b83df5957" />

For E745_R2_paired.fastq.gz:  

<img width="289" alt="Screenshot 2025-04-08 at 14 14 36" src="https://github.com/user-attachments/assets/6bf22c76-af44-4209-a4d9-f055af0da629" />

For E745_R2_unpaired.fastq.gz:  

<img width="284" alt="Screenshot 2025-04-08 at 14 15 13" src="https://github.com/user-attachments/assets/30f98217-35d4-4613-89bf-adddf8cad2ef" />

### INTEPRETATION
The FastQC summary after trimming showed a combination of successes and new concerns. On the positive side, base-level quality was good, adapter content was good, and there were no ambiguous base calls (Per base N content). However, several modules returned warnings, most notably Sequence Length Distribution, reflecting the uneven read lengths introduced by trimming.

Other modules like Per sequence GC content, Overrepresented sequences, and Per sequence quality scores flagged additional biases and variability. These likely stem from the relatively harsh trimming parameters—particularly MINLEN=36—which may have led to the loss of shorter but potentially valuable reads and introduced imbalances in sequence composition.

While the trimming step clearly improved overall read quality, it also illustrates the delicate balance between cleaning the data and preserving biological information. Trimming too much can compromise read depth and coverage, especially in hybrid assemblies where short reads play a key role in polishing.

To better assess the impact of trimming on assembly performance, I decided to perform both trimmed and untrimmed assemblies. This will help identify which strategy yields the most complete and accurate genome reconstruction.
