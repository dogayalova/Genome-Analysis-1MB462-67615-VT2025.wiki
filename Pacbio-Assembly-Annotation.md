# PacBio Assembly Annotation Using Prokka

- The preview of the script for this analysis is as follows:

```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 1
#SBATCH -t 00:15:00
#SBATCH -J annotation
#SBATCH -o prokka.out
#SBATCH -e prokka.err
#SBATCH --mail-user=dogayalova@gmail.com
#SBATCH --mail-type=ALL


module load bioinfo-tools
module load prokka


OUTPUT_DIR="/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-PacBio/Prokka-Annotation"
GENOME_FILE="/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-PacBio/Canu-Assembly/E745.contigs.fasta"


prokka --outdir ${OUTPUT_DIR}/prokka --prefix pacbio_assembly --genus Enterococcus --species faecium ${GENOME_FILE} 
```


- I obtained the following .txt file as one of the results:

```
[doya3905@rackham3 prokka]$ cat pacbio_assembly.txt 
organism: Enterococcus faecium strain 
contigs: 10
bases: 3115044
CDS: 3093
rRNA: 18
tRNA: 70
tmRNA: 1
```

Result in the paper for Enterococcus faecium strain E745, complete genome assembly annotation (GenBank: CP014529– CP014535) is: 

```
contigs: 7
bases: 3.2 Mb
CP014529.1
CDS: 3076
rRNA: 18
tRNA: 71
tmRNA: 1

```
- Also, the visualization created with Artemis of the annotation can be seen under the [Visualization](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/Visualization) link. 