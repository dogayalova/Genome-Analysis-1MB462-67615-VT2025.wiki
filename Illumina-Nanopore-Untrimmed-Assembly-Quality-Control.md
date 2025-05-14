# Quality Control of Illumina/Nanopore Assembly without trimming (QUAST)

To test whether avoiding trimming would preserve more read information and improve assembly quality, I performed a hybrid genome assembly using the untrimmed Illumina and Nanopore reads. The reads were already of relatively high quality, which initially justified skipping the trimming step. However, the resulting assembly still exhibited poor performance, as reflected in the [QUAST report](https://github.com/user-attachments/files/19679683/report.pdf).

Despite retaining the full read lengths, the assembly did not significantly improve and remained inferior to the PacBio-only assembly. This outcome suggests that simply avoiding trimming is not sufficient to rescue assembly quality, and that the challenges lie deeper—potentially in factors such as coverage distribution, error correction, or the inherent limitations of hybrid short-read assemblies.

The possible reasons behind this poor performance are discussed in detail in the previous section on the [trimmed Illumina/Nanopore assembly](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Illumina-Nanopore-Trimmed-Assembly-Quality-Control), and likely still apply here—including algorithmic limitations, repeat resolution challenges, and hybrid sequencing artifacts.

Given these results, I decided to move forward with the PacBio-based assembly for all downstream analyses, including the RNA-seq workflow. The higher continuity, fewer errors, and overall assembly quality make it a more reliable foundation for transcriptomic analysis.