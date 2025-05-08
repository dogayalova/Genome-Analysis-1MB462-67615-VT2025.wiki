## The Goal of the Project


The goal of this study is to replicate the experiments in the paper "Zhang, X., de Maat, V., Guzmán Prieto, A.M. et al. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics 18, 893 (2017). https://doi.org/10.1186/s12864-017-4299-9" with the same data used. This paper focuses on Enterococcus faecium which is an important cause for hospital-acquired infections in gastrointestinal tract since this species can translocate from gut to bloodstream. The main question to be answered in the paper is that how this species grow and survive in human serum. To identify the genes involved, RNA-seq analysis was conducted to compare the gene expression in serum (poor in nutrients) and rich- medium. Also, Tn-seq was performed to identify the genes taking place in growth in the serum. In this project, same study will be performed with the same data. However, the software used for analyses will differ. In conclusion, the results obtained from this study will be compared to the results in the paper and finally, a biological and technical interpretation will be done.


Here are the sample types and data types along with the paper specific questions that gives an overview of the paper.

## Sample Types and Data Types  

| **Sample Type**                  | **Data Type**                                        | **Description** |
|----------------------------------|----------------------------------------------------|---------------|
| *E. faecium* E745                | **Genome sequencing data**                         | Sequenced using **Illumina, PacBio, and Oxford Nanopore** technologies. |
| *E. faecium* E745 in rich medium | **RNA-Seq data**                                  | Transcriptome data obtained under normal growth conditions. |
| *E. faecium* E745 in heat-inactivated serum | **RNA-Seq data** | Transcriptome data under human serum conditions to study gene expression changes. |
| *E. faecium* E745 mutants (Tn-Seq library) | **Tn-Seq data** | Identifying essential genes for growth in human serum. |
| *E. faecium* E745 plasmids       | **Plasmid sequencing & analysis**                 | To identify extra-chromosomal genetic elements. |
| *E. faecium* E745 under antibiotic stress | **SNP analysis & antibiotic resistance genes** | Genome analyzed for mutations related to antibiotic resistance. |
| Closely related *E. faecium* strain | **Synteny comparison**                           | Comparative genomics with another *E. faecium* strain to study structural differences. |

- Dataset for this paper is accessible on the [link](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP021008&o=acc_s%3Aa). Also, it can be accessed from http://www.ncbi.nlm.nih.gov/sra with the code [PRJEB19025](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19025).

- Metadata for the paper is retrieved from the source mentioned above : [SraRunTable.csv](https://github.com/user-attachments/files/19780886/SraRunTable.csv)

## Paper specific questions, Paper 1
•	Why was Enterococcus faecium selected for this study, what aspect of it did the authors focus on?  

Because Enterococcus faecium is an important cause for hospital-acquired infections in gastrointestinal tract (especially in immunosuppressed patients) and it has been showing resistance to multiple antibiotics, such as β-lactams, aminoglycosides and vancomycin. Thus, it is more difficult to treat infections caused by this species compared to other enterococci.  Moreover, this species can translocate from gut to bloodstream and the mechanism behind it has not been studied.  Therefore, the authors focused on potential genes that helps to grow in serum and in virulence. 

•	What different kinds of sequencing data were used for the genome assembly? Why did they use more than one technique?  

They used different techniques to ensure high coverage and accuracy of the assembly. They used Short (Illumina) and Long Read Sequencing (PacBio/ONT). 

•	How was the assembly curated and annotated? Can you think of other ways of doing this?

The E. faecium E745 genome was sequenced using Illumina HiSeq, Pacific Biosciences RS II SMRT, and Oxford Nanopore MinION platforms. PacBio reads were corrected and assembled with the Celera assembler, followed by alignment of Illumina reads using BWA to refine the assembly into 15 contigs, including one full 2.77 Mbp chromosome. Plasmid identification involved aligning contigs to NCBI GenBank, confirming five circular plasmids and five other contigs, with the order verified by gap-spanning PCR. An unresolved gap was filled using SPAdes with Illumina and MinION reads. Errors were corrected with SAMtools, and the final genome was annotated using Prokka. Alternative approaches could include using more advanced assemblers or incorporating additional long-read sequencing technologies to improve assembly accuracy.


•	What is read trimming and why is it useful?  

Read trimming is simply cleaning the read sequences from adapter sequences and low quality bases. Its useful since it improves the quality of the assembly and ensures reliable analysis results. 

•	What is differential expression analysis and what was it used for in this study?  

It is a method in biology that shows the expression differences of genes under different conditions as a comparison. In this study, it was used to discover the genes responsible for the growth and survival of E. faecium in human serum by comparing the expression levels for human serum and a rich medium.

•	Why do they compare the gene expression of E. faecium growing in human serum versus a rich medium? 

Because human serum does not provide a rich medium for E. faecium to grow and survive, and they compare those two mediums to see the expression levels of the genes and find a significant gene that might have an effect of its survival in human serum.

•	What is a transposon and how does its incorporation affect a gene (is the gene function turned on or off)?  

Transposon is a mobile genetic element. It can inactivate, activate or alternate the gene expression. If it is inserted into a coding region,  it can disrupt with the transcription. It might also carry some regulatory elements that would enhance the gene expression. Finally, transposons might be inserted into the genes such that it wouldn’t cause inactivation of the gene but result in alternative splicing of the gene, changing its expression pattern. However, in most cases it disrupts the gene function as it was used for this feature in this study.

•	What genes did they find to be important for pathogenicity in humans, how did they come to this conclusion?  

Genes involved in carbohydrate metabolism and nucleotide biosynthesis. A gene cluster with a role in purine biosynthesis was upregulated in serum compared to rich medium.  Genes involved in de novo nucleotide biosynthesis (including pyrK_2, pyrF, purD, purH) and a gene encoding a phosphotransferase system subunit (manY_2) were the important genes for pathogenicity.  They came to this conclution by: 1)RNA-seq resuts gave a comparison between mediums and the differential expression patterns and 2)Tn-seq results were informative as those genes could be compared with their mutant variants in asseseing their effect, as well as the removal of those genes from the library showing impaired growth in serum.

•	What do they hope these genes will be used for?  

Drug targets.

•	What were the main results and conclusions of this study?  

Nucleotide biosynthesis and carbohydrate metabolism are critical metabolic pathways for the proliferation and survival of E. faecium in the bloodstream and these identified genes can serve as drug targets for new anti-infectives in treatment of bloodstream-infections by multi-drug resistant E. faecium.
 
