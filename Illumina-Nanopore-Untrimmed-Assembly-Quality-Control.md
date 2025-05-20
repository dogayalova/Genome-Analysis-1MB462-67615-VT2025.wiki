## METHODS

```python
quast.py /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly-Without-Trimming/contigs.fasta \
  -o /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly-Without-Trimming-QUAST\
  -t 1\

```

## RESULTS

To test whether avoiding trimming would preserve more read information and improve assembly quality, I performed a hybrid genome assembly using the untrimmed Illumina and Nanopore reads. The reads were already of relatively high quality, which initially justified skipping the trimming step. However, the resulting assembly still exhibited poor performance, as reflected in the [QUAST report](https://github.com/user-attachments/files/19679683/report.pdf).


<img width="536" alt="Screenshot 2025-05-14 at 15 53 19" src="https://github.com/user-attachments/assets/69c1a512-dcec-4071-8dca-348f630068c9" />

- 16 contigs with the longest one being 840748bp is not optimal and expected.


<img width="599" alt="Screenshot 2025-05-14 at 15 53 46" src="https://github.com/user-attachments/assets/9d0a3a11-6a82-4f62-ae81-bd582eb2a61d" />
 
- N50 and L50 scores indicate a fragmented assembly. Largest contig should have covered most of the genome, meaning L50 = 1 is the ideal score while here the L50 score is 3. N50 score also shows that the contigs that cover the half of the genome is at least 488,217 bp long, whereas it was nearly 2.7 Mb in PacBio assembly, one contig covering most of the genome. 

<img width="556" alt="Screenshot 2025-05-14 at 16 06 42" src="https://github.com/user-attachments/assets/726e6d2f-6e7e-49dc-bd36-4bbc34019e4a" />


- The cumulative length plot reaches the expected total genome size (~3.1 Mb), indicating that the overall coverage is sufficient. However, the gradual rise in cumulative length suggests a fragmented assembly, where no single contig dominates the genome representation. In high-quality bacterial assemblies, we expect a steep curve dominated by one or two large contigs. Here, the flatter profile reflects a dispersed genome across many contigs, consistent with the observed N50 (488,217 bp) and L50 (3).


<img width="564" alt="Screenshot 2025-05-14 at 16 20 01" src="https://github.com/user-attachments/assets/a2387671-d6f5-49fa-b7e2-02193bd1d79a" />

- GC content is around 37–38%, which lifts the possibility of that being the cause of poor quality. This value suggests that the assembled contigs are consistent with the expected genome composition and free from major contamination problems.

<img width="550" alt="Screenshot 2025-05-14 at 16 12 02" src="https://github.com/user-attachments/assets/662bc276-bc94-4bd8-9bbc-0b4b988f933f" />

- Coverage histogram shows a long tail towards the right rather than giving a single peak around 30-100X. This indicates a poor coverage and might be stemming from not ideal read quality, misassembly and overlaps especially in repetitive or GC rich regions. 

<img width="576" alt="Screenshot 2025-05-14 at 16 18 28" src="https://github.com/user-attachments/assets/20a3b6ac-981f-4de8-bc81-945e7c002424" />

- Contigs coverage histogram shows a spread-out pattern, while the ideal shape is a peak indicating a single contig with high coverage.


## DISCUSSION

Despite retaining the full read lengths, the assembly did not significantly improve and remained inferior to the PacBio-only assembly. This outcome suggests that simply avoiding trimming is not sufficient to rescue assembly quality, and that the challenges lie deeper—potentially in factors such as coverage distribution, error correction, or the inherent limitations of hybrid short-read assemblies.

The possible reasons behind this poor performance are discussed in detail in the previous section on the [trimmed Illumina/Nanopore assembly](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Illumina-Nanopore-Trimmed-Assembly-Quality-Control), and likely still apply here. The suboptimal quality of the assembly generated using SPAdes is likely attributable to several factors, including inherent limitations of the assembly algorithm, difficulties in resolving repetitive genomic regions, and artifacts introduced by hybrid sequencing approaches. Additionally, poor assembly quality may result from insufficient sequencing coverage, sequencing errors, or gaps in the data, all of which complicate accurate genome reconstruction.

Given these results, I decided to move forward with the PacBio-based assembly for all downstream analyses, including the RNA-seq workflow. The higher continuity, fewer errors, and overall assembly quality make it a more reliable foundation for transcriptomic analysis.
