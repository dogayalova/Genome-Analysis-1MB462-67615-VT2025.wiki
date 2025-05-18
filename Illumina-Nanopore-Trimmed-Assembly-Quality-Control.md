## METHODS

```python
quast.py /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly/contigs.fasta \
  -o /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly-QUAST\
  -t 1\
```
## RESULTS

The quality of the hybrid assembly using trimmed Illumina and Nanopore reads was notably poor, as indicated in the [QUAST report](https://github.com/user-attachments/files/19667599/report.pdf).



## DISCUSSION

For genome assembly, I used high-quality Illumina reads which initially showed excellent per-base quality scores. However, during preprocessing, I trimmed adapters and low-quality ends, which slightly reduced the overall quality of the reads. This step, though, was essential to eliminate technical artifacts and improve the accuracy of downstream assembly. I performed the assembly using SPAdes, which reconstructs genomes by building and simplifying a de Bruijn graph from short k-mers. SPAdes is particularly well-suited for Illumina data and includes careful error correction steps to improve contig accuracy. I hypothesized that this would be improved with the addition of long-read data, Nanopore, which handles repetitive and complex regions better. While bacterial genomes like Enterococcus faecium are usually compact and not rich in repeats, other issues like misassemblies or read errors can still affect quality. 

This outcome was somewhat expected, given that the untrimmed Illumina reads were already of reasonably high quality. The trimming step, while improving per-base quality metrics, also shortened the reads significantly—leading to a loss of information and ultimately reducing the quality of the final assembly.

In summary, trimming did not enhance, but rather hindered, the assembly process in this case. This highlights the importance of evaluating the necessity and intensity of trimming based on the original read quality and the assembly context.