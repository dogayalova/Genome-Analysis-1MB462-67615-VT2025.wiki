Before going into detail, an overview of the project plan in terms of input/process/output is as follows:  

Genome Assembly & Annotation
* 	Input: Raw sequencing reads (PacBio for basic analyses / Illumina and Nanopore for extra analyses)
* 	Process: Quality control (FastQC), trimming (Trimmomatic), assembly (Flye or Canu for PacBio, SPAdes for Illumina and Nanopore), annotation (Prokka), assembly evaluation (Quast, MUMmerplot or BCFtools)
* 	Output: Assembled and annotated genome 

RNA-seq Analysis
* 	Input: Raw RNA-seq reads
* 	Process: Quality control (FastQC), trimming (Trimmomatic), alignment (BWA), differential expression analysis (HTSeq)
* 	Output: List of differentially expressed genes between serum and rich medium 

Tn-seq Analysis
* 	Input: Tn-seq reads from mutant library (Illumina)
* 	Process: Quality control (FastQC), trimming (Trimmomatic), read alignment (BWA, Bowtie 2 was used in the paper), gene essentiality analysis (TRANSIT).
* 	Output: List of genes required for growth in serum


![diagram-export-4-6-2025-9_37_53-PM](https://github.com/user-attachments/assets/f12c714c-7e5a-4234-810c-6355c5bbb576)
*Quality check is before and after trimming. 


# Step 1: Basic Analyses 

## Genome Assembly & Evaluation  

* Download the same raw sequencing data (Pacbio reads).
* Assemble genome using PacBio reads (Canu, Flye).
* Evaluate assembly quality with Quast, MUMmerplot or BCFtools. Report sequence coverage, base-calling and assembly errors. Compare the results with the paper. 
* Perform structural and functional annotation (Prokka version 1.10).
* Compare synteny with a closely related genome (This can be done with MUMmer4 by generating a dot plot. For further visualization, SyMAP can be used for chromosome level synteny plots. Alternative for visualization is ACT (Artemis Comparison Tool)).


## RNA Reads Preprocessing 

* Perform quality check before and after trimming (FastQC).
* Trim low-quality reads and adapters (Trimmomatic).

## RNA-Seq Analysis 

* Align RNA-seq reads against assembled genome with BWA (Rockhopper was used in the paper).
* Perform differential expression analysis with HTseq (Rockhopper was used in the paper). Htseq requires the input BAM file to be sorted by coordinates. Sort BAM files with SAMtools. Count reads mapped to genes using HTseq-count. Htseq only counts the reads, additional analysis is needed for differentially expressed genes. Run the R script you created including the module DESeq2 and analyze the differentially expressed genes. 
* Compare gene expression between rich medium vs. heat-inactivated serum. Compare results with the paper. 

# Step 2: Extra Analyses  

## Additional Genome Assembly Approaches 

* Assemble genome using Illumina and Nanopore reads (SPAdes) by first ensuring the quality of the Illumina reads (FastQC).
* Map and correct errors using BWA-MEM with the -M option for the alignment (and for Illumina reads). Expected result based on the paper is 15 contigs, including one contig covering the entire 2.77 Mbp chromosome. 
* In this step, if any non-overlapping contigs were found, they will be BLASTed in the NCBI Genbank database to check if it’s a part of the plasmid pMG1. If a gap is found between two contigs in those contigs, assemble Illumina reads together with MinION 2D reads using the SPAdes assembler (version 3.0). Based on the paper, we expect to produce a contig that closes the gap, resulting in a complete assembly of this plasmid.
* Evaluate using additional quality metrics (BUSCO, Merqury).

## Plasmid & Variant Analysis

* Identify plasmids within the genome. Check for the non-overlapping reads and BLAST them on NCBI Genbank database to find the plasmids. 
* Detect genetic variations (SNPs) in different conditions (Snippy, GATK pipeline).
* Check for antibiotic resistance genes in the assembled genome sequence of E. faecium E745 with ResFinder. According to the paper, we expect vanA type and are carried on the 32.4-kbp plasmid pE745-2. Additional antibiotic resistance genes are trimethoprim resistance gene dfrG, which is located on plasmid pE745-6, and the chromosomally encoded macrolide resistance gene msrC.

## Tn-seq Analysis

* Perform quality check of Tn-seq reads from mutant library (Illumina) before and after trimming (FastQC).
* Trim low-quality reads and adapters (Trimmomatic).
* Perform read mapping with BWA (Bowtie 2 was used in the paper).
* Identify transposon insertion sites, count insertions per gene, normalize insertion counts, compare transposon insertion frequencies between conditions and identify essential genes using Tn5Gaps or TRANSIT. 
* Identify essential genes required for growth in human serum based on Tn-Seq data analysis. Compare results with the paper. 

## Also in the paper

* Generate a maximum likelihood phylogenetic tree based on the core genome of E. faecium E745 and an additional 72 E. faecium strains using ParSNP with settings -c (forcing inclusion of all genome sequences) and-x (enabling recombination detection and filtering). Visualize the tree using MEGA 7.0.26. We expect that E.faecium E745 is a clade A-1 strain.
