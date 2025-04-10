# Pre-Quality Control for Illumina reads as a Preparation for Illumina/Nanopore Assembly (Extra Analyses)
- I created a folder called **"Genome-Assembly-IlluminaNanopore"**. Inside that, I created another folder called **"Illumina-PreFastQC
"**. All the results will be here. 
- I created my script by 
```python
nano Illumina-PreFastQC.sh
```
- Here is a preview:
```python
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 1
#SBATCH -t 00:15:00
#SBATCH -J pre-fastqc-illumina
#SBATCH -o pre-fastqc-illumina.out
#SBATCH -e pre-fastqc-illumina.err
#SBATCH --mail-user=dogayalova@gmail.com
#SBATCH --mail-type=ALL


# Load FastQC module
module load bioinfo-tools
module load FastQC


# Run FastQC on all Illumina reads 
fastqc /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/*\
       --outdir /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-IlluminaNanopore/Illumina-PreFastQC

```



- Here, I specified **"#SBATCH --mail-type=ALL"** as I haven't done this in the PacBio assembly with Canu .sh file. Now I have all mails about my job and submission. 

- I downloaded the .html files with the command **"scp username@remote.server:/path/to/file.html /your/local/folder/"**

For E745-1.L500_SZAXPI015146-56_1_clean.fq.gz the result (in html format) is as follows:

[View QUAST Report](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html)

![Screenshot 2025-04-07 at 21 54 46](https://github.com/user-attachments/assets/c08dbaa1-0fd3-4498-948d-8db6f82588f1)
![Screenshot 2025-04-07 at 21 54 57](https://github.com/user-attachments/assets/fc1773e9-4caa-4363-a632-43fdff5ab008)
![Screenshot 2025-04-07 at 21 55 32](https://github.com/user-attachments/assets/ea265c39-8249-4837-ad1e-a8b8a31b9a11)
![Screenshot 2025-04-07 at 21 55 46](https://github.com/user-attachments/assets/6d941649-0639-4da3-8b4f-45588dd4f4e7)
![Screenshot 2025-04-07 at 21 56 06](https://github.com/user-attachments/assets/0ba1880b-5a78-49dd-b7a5-3d1864ebf2d9)
![Screenshot 2025-04-07 at 21 56 22](https://github.com/user-attachments/assets/554fb309-caa4-4775-90f6-a48797491d8f)
![Screenshot 2025-04-07 at 21 56 33](https://github.com/user-attachments/assets/22931232-e8b1-4c44-90cb-bd020770b5a4)
![Screenshot 2025-04-07 at 21 56 50](https://github.com/user-attachments/assets/7986e094-81b4-4fc8-9268-7941f9d3c0db)
![Screenshot 2025-04-07 at 21 57 04](https://github.com/user-attachments/assets/d2ad09ac-f419-41dc-affd-04129c8c8f05)
![Screenshot 2025-04-07 at 21 57 16](https://github.com/user-attachments/assets/68b8554c-6a0e-40a0-8fe1-3f092435a023)
![Screenshot 2025-04-07 at 21 57 28](https://github.com/user-attachments/assets/89312a3b-28bf-4e71-8ab5-cd53c9d8384c)

- For E745-1.L500_SZAXPI015146-56_2_clean.fq.gz the result (in html format) is as follows:
![Screenshot 2025-04-07 at 22 00 46](https://github.com/user-attachments/assets/c83ac0e8-a5d5-4312-a706-67a871f1ec51)
![Screenshot 2025-04-07 at 22 00 58](https://github.com/user-attachments/assets/d2903c41-309f-48fb-af1a-59871c316878)
![Screenshot 2025-04-07 at 22 01 11](https://github.com/user-attachments/assets/0916431d-f379-4e83-afae-a14943a9516f)
![Screenshot 2025-04-07 at 22 01 36](https://github.com/user-attachments/assets/7c926a04-2472-4aa6-8936-6f5a12d4a461)
![Screenshot 2025-04-07 at 22 01 55](https://github.com/user-attachments/assets/261082a9-5559-453c-8286-1b3c8aa2b8f2)
![Screenshot 2025-04-07 at 22 02 29](https://github.com/user-attachments/assets/31e21cfb-e675-4717-8c81-7580f294ce82)
![Screenshot 2025-04-07 at 22 02 43](https://github.com/user-attachments/assets/df7d224f-829f-4466-a3a3-061dd752f143)
![Screenshot 2025-04-07 at 22 02 58](https://github.com/user-attachments/assets/16e62737-bd64-4b60-b2db-4ef859d053f3)
![Screenshot 2025-04-07 at 22 03 12](https://github.com/user-attachments/assets/006faa59-f89c-4191-8fe7-c872411a98ed)
![Screenshot 2025-04-07 at 22 03 27](https://github.com/user-attachments/assets/2d5e2ec9-f895-4bf7-9abf-6732fc7ffa56)
![Screenshot 2025-04-07 at 22 03 39](https://github.com/user-attachments/assets/b708c149-977e-48d6-b0e8-b831c20b59b9)

# Post-Quality Control for Illumina reads after trimming as a Preparation for Illumina/Nanopore Assembly (Extra Analyses)
- After trimming, per base quality of the reads increased but the sequence length distributions gave error. An overview is as follows:

For E745_R1_paired.fastq.gz:  

<img width="278" alt="Screenshot 2025-04-08 at 14 13 50" src="https://github.com/user-attachments/assets/0583d6cf-8684-4650-ab0e-5bb12b10b0b8" />

For E745_R1_unpaired.fastq.gz:  

<img width="282" alt="Screenshot 2025-04-08 at 14 14 14" src="https://github.com/user-attachments/assets/004512e5-7823-4a3f-b622-d90b83df5957" />

For E745_R2_paired.fastq.gz:  

<img width="289" alt="Screenshot 2025-04-08 at 14 14 36" src="https://github.com/user-attachments/assets/6bf22c76-af44-4209-a4d9-f055af0da629" />

For E745_R2_unpaired.fastq.gz:  

<img width="284" alt="Screenshot 2025-04-08 at 14 15 13" src="https://github.com/user-attachments/assets/30f98217-35d4-4613-89bf-adddf8cad2ef" />

# Quality Control of PacBio Assembly with QUAST

- The quality of the PacBio reads were in high quality. The report could be downloaded here: [report.pdf](https://github.com/user-attachments/files/19649210/report.pdf)


# Quality Control of Illumina/Nanopore Assembly with trimming (QUAST)
- The quality of the assembly is not good. [report.pdf](https://github.com/user-attachments/files/19667599/report.pdf)


# Quality Control of Illumina/Nanopore Assembly without trimming (QUAST)
- The quality is still not good compared to PacBio assembly. [report.pdf](https://github.com/user-attachments/files/19679683/report.pdf)


