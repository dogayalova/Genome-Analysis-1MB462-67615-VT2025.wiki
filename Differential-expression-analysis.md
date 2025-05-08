- In the paper, RNA-seq libraries were prepared using the ScriptSeq Complete Kit (Bacteria). This kit employs a strand-specific protocol that retains the directionality of the original RNA transcripts. Thus, to accurately count reads with HTSeq while considering strand specificity, I tried setting the --stranded parameter to reverse. Also used flags in the htseq-count command to specify other parameters. Moreover, I converted pacbio_assembly.gff to .gtf format with AGAT. Also, I had problems with disc space, so I had to direct the out and err files to the OUTDIR. This approach resulted in low quality (low no-feature count) and I had to fix this code. 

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

- Next, I fixed the code and got it to work properly. I used the original .gff file from the prokka annotation and set the strand to yes. You can find the code and the resulting result below:


```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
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
GFF=/proj/uppmax2025-3-3/nobackup/work/doga/pacbio_assembly_no_fasta.gff
BAMDIR=/proj/uppmax2025-3-3/nobackup/work/doga


# Serum samples
htseq-count -f bam -r pos -s yes -t CDS -i ID $BAMDIR/ERR1797969_mapped.sorted.bam $GFF > $OUTDIR/ERR1797969_counts_yes.txt 
 
htseq-count -f bam -r pos -s yes -t CDS -i ID $BAMDIR/ERR1797970_mapped.sorted.bam $GFF > $OUTDIR/ERR1797970_counts_yes.txt 

htseq-count -f bam -r pos -s yes -t CDS -i ID $BAMDIR/ERR1797971_mapped.sorted.bam $GFF > $OUTDIR/ERR1797971_counts_yes.txt 

```

- I did the same for BH samples as well. 


### RESULTS 
```python
ERR1797969_counts_yes.txt
__no_feature	4198810
__ambiguous	554950
__too_low_aQual	237392
__not_aligned	234207
__alignment_not_unique	0


ERR1797970_counts_yes.txt
__no_feature	4526935
__ambiguous	658750
__too_low_aQual	280865
__not_aligned	247849
__alignment_not_unique	0


ERR1797971_counts_yes.txt
__ambiguous	588175
__too_low_aQual	262464
__not_aligned	246122
__alignment_not_unique	0


ERR1797972_counts_yes.txt
__no_feature	993164
__ambiguous	1025284
__too_low_aQual	159269
__not_aligned	197729
__alignment_not_unique	0


ERR1797973_counts_yes.txt
EJCDLKNP_03182	120
__no_feature	974518
__ambiguous	1124178
__too_low_aQual	149475
__not_aligned	187421
__alignment_not_unique	0

ERR1797974_counts_yes.txt
__no_feature	938370
__ambiguous	961970
__too_low_aQual	139659
__not_aligned	172093
__alignment_not_unique	0
```

### INTERPRETATION

