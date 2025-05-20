## METHODS

```python
quast.py /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly/contigs.fasta \
  -o /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly-QUAST\
  -t 1\
```
## RESULTS

The quality of the hybrid assembly using trimmed Illumina and Nanopore reads was notably poor, as indicated in the [QUAST report](https://github.com/user-attachments/files/19667599/report.pdf).

![Screenshot 2025-05-19 at 00 19 03](https://github.com/user-attachments/assets/bc9c5d3b-51cc-4816-b989-65f36d6be60a)   
* 18 contigs with the longest one being 840748bp is not optimal and expected.

![Screenshot 2025-05-19 at 00 19 56](https://github.com/user-attachments/assets/2df24cb7-c6dd-4484-a537-bfde68ec4d5d)   
* N50 and L50 scores indicate a fragmented assembly. Largest contig should have covered most of the genome, meaning L50 = 1 is the ideal score while here the L50 score is 3. N50 score also shows that the contigs that cover the half of the genome is at least 488,217 bp long, whereas it was nearly 2.7 Mb in PacBio assembly, one contig covering most of the genome.

![Screenshot 2025-05-19 at 00 21 09](https://github.com/user-attachments/assets/ed5a7edc-0d50-4688-8ed5-dd53802773de)   
* The cumulative length plot reaches the expected total genome size (~3.1 Mb), indicating that the overall coverage is sufficient. However, the gradual rise in cumulative length suggests a fragmented assembly, where no single contig dominates the genome representation. In high-quality bacterial assemblies, we expect a steep curve dominated by one or two large contigs. Here, the flatter profile reflects a dispersed genome across many contigs, consistent with the observed N50 (488,217 bp) and L50 (3).

![Screenshot 2025-05-19 at 00 21 55](https://github.com/user-attachments/assets/cfde45a4-8042-48fa-8027-44d539ef2896)   
* GC content is around 37–38%, which lifts the possibility of that being the cause of poor quality. This value suggests that the assembled contigs are consistent with the expected genome composition and free from major contamination problems.

![Screenshot 2025-05-19 at 00 24 10](https://github.com/user-attachments/assets/38e6d9ec-bd93-4bbe-8f67-b00c641a06fa)   
* Coverage histogram shows a long tail towards the right rather than giving a single peak around 30-100X. This indicates a poor coverage and might be stemming from not ideal read quality, misassembly and overlaps especially in repetitive or GC rich regions.

![Screenshot 2025-05-19 at 00 24 53](https://github.com/user-attachments/assets/67e397c9-7044-4f2c-9bef-7b9dd751252d)   
* Contigs coverage histogram shows a spread-out pattern, while the ideal shape is a peak indicating a single contig with high coverage.

## DISCUSSION

For genome assembly, I used high-quality Illumina reads which initially showed excellent per-base quality scores. However, during preprocessing, I trimmed adapters and low-quality ends, which slightly reduced the overall quality of the reads. This step, though, was essential to eliminate technical artifacts and improve the accuracy of downstream assembly. I performed the assembly using SPAdes, which reconstructs genomes by building and simplifying a de Bruijn graph from short k-mers. SPAdes is particularly well-suited for Illumina data and includes careful error correction steps to improve contig accuracy. I hypothesized that this would be improved with the addition of long-read data, Nanopore, which handles repetitive and complex regions better. While bacterial genomes like Enterococcus faecium are usually compact and not rich in repeats, other issues like misassemblies or read errors can still affect quality. 

This outcome was somewhat expected, given that the untrimmed Illumina reads were already of reasonably high quality. The trimming step, which decreased the quality of the reads, also shortened/discarded the reads significantly, leading to a loss of information and ultimately reducing the quality of the final assembly.

In summary, trimming did not enhance, but rather hindered, the assembly process in this case. This highlights the importance of evaluating the necessity and intensity of trimming based on the original read quality and the assembly context. Next, I experimented with assembling the genome from untrimmed reads to see if the problem was with the read quality.