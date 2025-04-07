# Genome Assembly with PacBio Reads Using Canu 

- I didn't do quality check since Canu itself does it in the beginning of the analysis. 
- I created a folder having the directory **"/home/doya3905/Genome-Analysis-1MB462-67615-VT2025/Genome-Assembly-PacBio"**. I directed my results to be in this folder while using the data in the directory **"/proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*"**

- I directly created my .sh file by **"nano Genome-Assembly-PacBio.sh"** which is then pushed to GitHub and is accessible in the Code section. Here is a preview:


<img width="735" alt="Screenshot 2025-04-07 at 15 06 23" src="https://github.com/user-attachments/assets/99ac3532-2248-4616-91ad-f8ddba76b3a6" />


- I submitted the job using **"sbatch Genome-Assembly-PacBio.sh"**.
- I noted down core as 4 in the .sh file but it used 1 core (NODES=1).
- I checked the **canu.err** file and encountered some errors about not specifying the version of Canu, maxThreads number and useGrid = False. I continued by removing maxThreads line and useGrid line and also specifying **"module load canu/2.2"**.
- I checked the status of my job in UPPMAX with the command **"squeue -M snowy -u doya3905"**.
- I forgot to add the line to send an email when it starts and finishes (corrected in future analyses) so I didn't get mails.
- The results can be seen as such: 

<img width="849" alt="Screenshot 2025-04-07 at 17 01 07" src="https://github.com/user-attachments/assets/1a2878c7-a909-45c9-bc10-cfa7a862f3bc" />


