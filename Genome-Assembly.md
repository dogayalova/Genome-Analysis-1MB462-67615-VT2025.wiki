# Genome Assembly with PacBio Reads Using Canu 

- I didn't do quality check since Canu itself does it in the beginning of the analysis. 
- I created a folder having the directory **"/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-PacBio"**. I directed my results to be in this folder while using the data in the directory **"/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*"**

- I directly created my .sh file by:
```python
nano Genome-Assembly-PacBio.sh 
```

which is then pushed to GitHub and is accessible in the Code section. Here is a preview:

```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 05:00:00
#SBATCH -J canu_assembly
#SBATCH -o canu.out
#SBATCH -e canu.err
#SBATCH --mail-user dogayalova@gmail.com

module purge
module load bioinfo-tools
module load canu/2.2


# Run Canu
canu -p E745 -d /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-PacBio genomeSize=2.8m \
     -pacbio-raw /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/* \
     


#-p E745: prefix for output files
#-d /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-PacBio: folder where output will go
#genomeSize=2.8m: estimate of genome size in megabases (adjust this for E. faecium)
#-pacbio: you’re using PacBio reads
#maxThreads = 1 specifies the number of cores used
#useGrid=false: if you're not using Canu's grid mode (makes it simpler on HPC)


```


- I submitted the job using **"sbatch Genome-Assembly-PacBio.sh"**.
- I noted down core as 4 in the .sh file but it used 1 core (NODES=1).
- I checked the **canu.err** file and encountered some errors about not specifying the version of Canu, maxThreads number and useGrid = False. I continued by removing maxThreads line and useGrid line and also specifying **"module load canu/2.2"**.
- I checked the status of my job in UPPMAX with the command **"squeue -M snowy -u doya3905"**.
- I forgot to add the line to send an email when it starts and finishes (corrected in future analyses) so I didn't get mails.
- The preview of the results can be seen as such: 

```python
[doya3905@rackham3 Canu-Assembly]$ grep ">" E745.contigs.fasta 
>tig00000001 len=2762476 reads=10775 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-2762476
>tig00000002 len=199383 reads=580 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-199383
>tig00000003 len=22773 reads=36 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-22773
>tig00000004 len=14735 reads=7 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-14735
>tig00000005 len=40014 reads=124 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=5972-38394
>tig00000006 len=15014 reads=14 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no trim=0-15014
>tig00000007 len=16045 reads=9 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2415-13170
>tig00000008 len=15429 reads=21 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=3410-12727
>tig00000009 len=24949 reads=28 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-24949
>tig00000012 len=4226 reads=6 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-4226

```

- Here, we see that first contig with the length 2762476 indicates a whole genome, agreeing with the previous study. Others are probably the plasmids there are mentioned in the paper. 


