Although the raw Illumina reads were of acceptable quality, I decided to perform trimming as an extra step to explore whether it could further improve the dataset for hybrid assembly. The trimming parameters were based on the guidelines provided in the [Trimmomatic manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) (see page 11).

While the selected parameters are widely used and considered standard, I found that they may have been somewhat too stringent in this context—particularly SLIDINGWINDOW:4:15 and MINLEN:36. Given that Illumina reads in this dataset are relatively short to begin with, applying such aggressive filters might have led to unnecessary data loss. This could potentially affect assembly performance, especially in a hybrid setup where short reads play a critical role in polishing long-read scaffolds.

The post-trimming quality evaluation can be viewed [here](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Quality-Check-of-Illumina-reads-for-Illumina-Nanopore-Assembly-after-trimming).

Below is a preview of the SLURM script used for trimming (Illumina-Trimming.sh):

```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 1
#SBATCH -t 00:10:00
#SBATCH -J trim_reads
#SBATCH -o trim.out
#SBATCH -e trim.err
#SBATCH --mail-user=dogayalova@gmail.com
#SBATCH --mail-type=ALL


module load bioinfo-tools
module load trimmomatic/0.39


READ1=/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz

READ2=/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz

OUTDIR=/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-IlluminaNanopore/Illumina-Trimming


trimmomatic PE -threads 1 \
  $READ1 $READ2 \
  $OUTDIR/E745_R1_paired.fastq.gz $OUTDIR/E745_R1_unpaired.fastq.gz \
  $OUTDIR/E745_R2_paired.fastq.gz $OUTDIR/E745_R2_unpaired.fastq.gz \
  ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
  LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

```

This script performs paired-end trimming and outputs both paired and unpaired reads, which can be useful for downstream tools that support mixed input. However, as discussed in the previous section, a more moderate trimming strategy may yield better overall results by preserving read length diversity without compromising too much on quality.



    