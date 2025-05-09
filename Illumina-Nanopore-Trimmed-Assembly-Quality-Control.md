### Assembly Quality Evaluation with QUAST


The quality of the hybrid assembly using trimmed Illumina and Nanopore reads was notably poor, as indicated in the [QUAST report](https://github.com/user-attachments/files/19667599/report.pdf). This outcome was somewhat expected, given that the untrimmed Illumina reads were already of reasonably high quality. The trimming step, while improving per-base quality metrics, also shortened the reads significantly—leading to a loss of information and ultimately reducing the quality of the final assembly.

SPAdes, which is designed for assembling short reads such as those from Illumina and Nanopore, uses a de Bruijn graph-based algorithm. One potential explanation for the poor performance could be bubble popping errors—a common issue in de Bruijn graph assemblers where ambiguous paths (caused by sequencing errors or polymorphisms) lead to fragmented or misassembled contigs. This could have been partially mitigated by scaffolding the assembly with long-read PacBio data, which excels at spanning repeat-rich and structurally complex regions.

More generally, the low assembly quality could be attributed to various factors, including:

- Assembly rearrangement errors

- Collapsed tandem or interspersed repeats

- Sequencing artifacts or read errors in both Illumina and Nanopore datasets

While repeat content is a common culprit in assembly failure, it is less likely to be the case here. Enterococcus faecium is a bacterial species with a relatively compact, streamlined genome. Most bacterial genomes are not highly repetitive compared to eukaryotic genomes, which makes this kind of error less probable—though not impossible.

In summary, trimming did not enhance, but rather hindered, the assembly process in this case. This highlights the importance of evaluating the necessity and intensity of trimming based on the original read quality and the assembly context.