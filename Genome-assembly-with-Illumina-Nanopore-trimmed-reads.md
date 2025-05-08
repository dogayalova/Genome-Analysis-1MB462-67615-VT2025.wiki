For this additional analysis, I explored two different approaches. In the first, I performed a hybrid genome assembly using trimmed Illumina paired-end reads combined with Nanopore long reads. In the second, I repeated the assembly using untrimmed Illumina reads alongside the same Nanopore data. Both versions of this analysis are documented and accessible through the Home page. 

### Genome Assembly with Trimmed Reads
Below is the SLURM script used for the hybrid assembly with trimmed reads:

```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 1
#SBATCH -t 05:00:00
#SBATCH -J spades
#SBATCH -o spades.out
#SBATCH -e spades.err
#SBATCH --mail-user=dogayalova@gmail.com
#SBATCH --mail-type=ALL

module load bioinfo-tools
module load spades/4.0.0

spades.py --pe1-1 /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/Illumina-
Trimming/E745_R1_paired.fastq.gz --pe1-2 /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/
Illumina-Trimming/E745_R2_paired.fastq.gz --nanopore /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/
E745_all.fasta.gz -o /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-IlluminaNanopore/IlluminaNanopore-Assembly

```

My initial hypothesis was that this hybrid assembly—combining high-accuracy short Illumina reads with long Nanopore reads for structural continuity—would outperform the PacBio-only assembly in terms of quality and contiguity. Hybrid strategies often provide complementary strengths: Illumina reads help correct base errors, while long reads resolve repetitive and complex regions.

However, the results did not support this expectation. The overall quality of the hybrid assembly was lower than that of the PacBio-only assembly. This could be due to several factors, including suboptimal read quality, insufficient coverage, or limitations in the SPAdes hybrid assembly algorithm when handling complex bacterial genomes.

You can compare the read quality [before trimming](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly) and [after trimming](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly-after-trimming). The QUAST report evaluating the quality of the trimmed-read hybrid assembly is available [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Illumina-Nanopore-Trimmed-Assembly-Quality-Control). 

