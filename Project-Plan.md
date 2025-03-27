Before going into detail, an overview of the project plan in terms of input/process/output is as follows:  

Genome Assembly & Annotation
* 	Input: Raw sequencing reads (Illumina/PacBio/Nanopore)
* 	Process: Quality control (FastQC), trimming (Trimmomatic), assembly (SPAdes), annotation (Prokka)
* 	Output: Assembled and annotated genome 

RNA-seq Analysis
* 	Input: Raw RNA-seq reads
* 	Process: Quality check, trimming, alignment (HISAT2/STAR), count matrix generation (HTSeq), differential expression analysis (DESeq2/EdgeR)
* 	Output: List of differentially expressed genes (DEGs). 

Tn-seq Analysis
* 	Input: Tn-seq reads from mutant library
* 	Process: Read alignment (Bowtie2), insertion site mapping (ARTIST/Tn-Seq Explorer), gene essentiality analysis
* 	Output: List of genes required for growth in serum


![diagram-export-3-27-2025-7_53_23-PM](https://github.com/user-attachments/assets/392422e1-1a0b-4344-9b4e-121a7c0e95ed)




# Step 1: Basic Analyses
## Genome Assembly & Evaluation
* Download the same raw sequencing data (Illumina + PacBio + Nanopore).
* Assemble genome using PacBio reads (Canu modern replacement for Celera, Flye).
* Map and correct errors using BWA-MEM with the -M option for the alignment and Illumina reads. Expected result based on the paper is 15 contigs, including one contig covering the entire 2.77 Mbp chromosome. 
* In this step, if any non-overlapping contigs were found, they will be aligned against the NCBI Genbank database to check if it’s a part of the plasmid pMG1. If a gap is found between two contigs in those contigs, assemble Illumina reads together with MinION 2D reads using the SPAdes assembler (version 3.0). Based on the paper, we expect to produce a contig that closes the gap, resulting in a complete assembly of this plasmid.
* Evaluate assembly quality with SAMtools. Report sequence coverage, base-calling and assembly errors. Compare the results with the paper. Alternative tools could be: QUAST, BUSCO, CheckM.
* Perform structural and functional annotation (Prokka version 1.10, alternative is RAST).
* Compare synteny with a closely related genome (Mauve, MUMmer).
* Generate a maximum likelihood phylogenetic tree based on the core genome of E. faecium E745 and an additional 72 E. faecium strains using ParSNP with settings -c (forcing inclusion of all genome sequences) and-x (enabling recombination detection and filtering). Visualize the tree using MEGA 7.0.26. We expect that E.faecium E745 is a clade A-1 strain.
## Reads Preprocessing
* Perform quality check before and after trimming (FastQC).
* Trim low-quality reads and adapters (Trimmomatic, Cutadapt).
## RNA-Seq Analysis
* Align RNA-seq reads against assembled genome with Rockhopper(HISAT2, STAR,Bowtie 2???, Trinity??, BWA??).
* Count gene expression levels with Rockhopper (tools: HTSeq, FeatureCounts).
* Compare gene expression between rich medium vs. heat-inactivated serum (tools: DESeq2, edgeR).
# Step 2: Extra Analyses
## Additional Genome Assembly Approaches
* Assemble genome using Illumina and Nanopore reads (SPAdes, Flye).
* Evaluate using additional quality metrics (BUSCO, CheckM, Merqury).
## Plasmid & Variant Analysis
* Identify plasmids within the genome (PlasmidFinder).
* Detect genetic variations (SNPs) in different conditions (Snippy, GATK pipeline).
## Functional & Essential Gene Analysis
* Check for antibiotic resistance genes in the assembled genome sequence of E. faecium E745 with ResFinder. We expect vanA type and are carried on the 32.4-kbp plasmid pE745-2. Additional antibiotic resistance genes are trimethoprim resistance gene dfrG, which is located on plasmid pE745-6, and the chromosomally encoded macrolide resistance gene msrC.
* Identify essential genes for growth in human serum based on Tn-Seq data analysis (Transit).
