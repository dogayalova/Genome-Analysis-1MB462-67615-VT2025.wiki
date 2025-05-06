- In the paper, RNA-seq libraries were prepared using the ScriptSeq Complete Kit (Bacteria). This kit employs a strand-specific protocol that retains the directionality of the original RNA transcripts. Thus, to accurately count reads with HTSeq while considering strand specificity, I tried setting the --stranded parameter to reverse. Also used flags in the htseq-count command to specify other parameters. Moreover, I converted pacbio_assembly.gff to .gtf format with AGAT.

```python
(base) [doya3905@rackham1 code]$ cat HTSeq-Serum.sh 
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 05:00:00
#SBATCH -J htseq_count_serum
#SBATCH -o htseq_count_serum.out
#SBATCH -e htseq_count_serum.err
#SBATCH --mail-user=dogayalova@gmail.com
#SBATCH --mail-type=ALL


# Load modules
module load bioinfo-tools
module load htseq

# Define paths
OUTDIR=/proj/uppmax2025-3-3/nobackup/work/doga
GTF=/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-PacBio/Prokka-Annotation/prokka/output.gtf
BAMDIR=/proj/uppmax2025-3-3/nobackup/work/doga


# Serum samples
htseq-count -f bam -r pos -s reverse -i ID $BAMDIR/ERR1797969_mapped.sorted.bam $GTF > $OUTDIR/ERR1797969_counts.txt 2>&1

htseq-count -f bam -r pos -s reverse -i ID $BAMDIR/ERR1797970_mapped.sorted.bam $GTF > $OUTDIR/ERR1797970_counts.txt 2>&1

htseq-count -f bam -r pos -s reverse -i ID $BAMDIR/ERR1797971_mapped.sorted.bam $GTF > $OUTDIR/ERR1797971_counts.txt 2>&1
```

- I had problems with disc space, so I had to direct the out and err files to the OUTDIR.