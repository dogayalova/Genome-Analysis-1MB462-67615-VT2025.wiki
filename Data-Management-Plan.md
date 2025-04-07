* Data Collection:

This study will use the Paper 1 specific data available on UPPMAX, which includes data for the genome assembly, RNA-seq and Tn-seq.

* Data Processing:

The data obtained will be processed by trimming and assembling, as well as differential gene expression analysis and identification of essential genes. 

* Storage & Security: 

Raw and processed data will be stored on Uppsala University’s secure servers with daily backups. For the raw data, another copy in a private directory will not be created. Only processed data will be in the private directory. 

* Documentation & Versioning: 

All datasets and processed data will be documented using metadata standards and version-controlled using Git. Daily log will be available on the projects wiki page. 

* Data Sharing & Compliance: 

Upon project completion, data will be deposited in public repositories following FAIR principles and ethical guidelines.


Here is a schema about how my files look in UPPMAX:

/home/doya3905/Genome-Analysis-1MB462-67615-VT2025---  

                                                     code  
                                                     Genome-Assembly-IlluminaNanopore	
                                                     Genome-Assembly-PacBio	
                                                     README.md  

Also it should be noted that for FastQC in Illumina reads analysis and PacBio Canu Genome assembly analysis, I did not have a solid classification method for code and results. Thus, I have copied the .sh files for those 2 analyses to the **"code"** folder in the main directory, /home/doya3905/Genome-Analysis-1MB462-67615-VT2025. Just for those 2 analyses, I will leave my sh files in the results folder as it is their first path and it is the best for not raising any confusion. After that, I will directly create the scripts and codes in the code file and will be ready to be pushed to GitHub from there. 
