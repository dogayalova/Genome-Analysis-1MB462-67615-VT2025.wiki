## METHODS

```python
spades.py --pe1-1 /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz --pe1-2 /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz --nanopore /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/E745_all.fasta.gz -o /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly-Without-Trimming

```

## RESULTS

I repeated the assembly using untrimmed Illumina reads alongside the same Nanopore data. Both versions of this analysis are documented and accessible through the Home page.

You can check the read quality [before trimming](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly). The QUAST report evaluating the quality of the untrimmed-read hybrid assembly and the interpretation of the results are accessible [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Illumina-Nanopore-Untrimmed-Assembly-Quality-Control).

## DISCUSSION

Even with untrimmed reads, the assembly quality remained low, suggesting that trimming was not the main issue. One possible reason could be sequencing artifacts, maybe from Nanopore reads, which can also have errors. Additionally, the coverage is uneven or too low in some regions, which SPAdes may struggle to assemble them correctly. Finally, if Illumina and Nanopore reads are not well balanced or synchronized in hybrid mode (one dominating in coverage), the hybrid assembly may become fragmented or inconsistent. To make the assembly quality better, k-mer size could be specified, and maybe different parameters (--isolate, --sc, --meta) could be tried to find the best fit for this data.