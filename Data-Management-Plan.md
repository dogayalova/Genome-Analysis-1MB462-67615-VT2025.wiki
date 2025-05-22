### Data Collection:

This study will use the Paper 1 specific data available on UPPMAX, which includes data for the genome assembly, RNA-seq and Tn-seq.

### Data Processing:

The data obtained will be processed by trimming and assembling, as well as differential gene expression analysis and identification of essential genes. 

### Storage & Security: 

Raw and processed data will be stored on Uppsala University’s secure servers with daily backups. For the raw data, another copy in a private directory will not be created. Only processed data will be in the private directory. Towards the end of the analysis, I encountered quota restrictions. Thus, I created some of my files in another directory. Detailed file system can be seen below. 

###  Documentation & Versioning: 

All datasets and processed data will be documented using metadata standards and version-controlled using Git. Daily log will be available on the projects wiki page. 

### Data Sharing & Compliance: 

Upon project completion, data will be deposited in public repositories following FAIR principles and ethical guidelines.


### File system on UPPMAX:

```
Genome-Analysis-1MB462-67615-VT2025/
├── code/
│   ├── Act-Pacbio-Assembly.sh
│   ├── Act-Pacbio-Synteny.sh
│   ├── BH-BWA.sh
│   ├── deseq2.sh
│   ├── deseq2_analysis.R
│   ├── Genome-Assembly-PacBio.sh
│   ├── HTSeq-BH-strandyes.sh
│   ├── HTSeq-Serum-strandyes.sh
│   ├── Illumina-PostFastQC.sh
│   ├── Illumina-PreFastQC.sh
│   ├── Illumina-Trimming.sh
│   ├── IlluminaNanopore-Assembly.sh
│   ├── IlluminaNanopore-Assembly-QUAST.sh
│   ├── IlluminaNanopore-Assembly-Without-Trimming.sh
│   ├── IlluminaNanopore-Assembly-Without-Trimming-QUAST.sh
│   ├── Mauve-PacBio-Assembly.sh
│   ├── MUMmer-Pacbio-Assembly.sh
│   ├── Pacbio-Assembly-Prokka-Annotation.sh
│   ├── Plasmid_Blast.sh
│   ├── QUAST-After-PacBio-Assembly.sh
│   ├── RNA-BH-Trim.sh
│   ├── RNA-Seq_BH-PostFastQC.sh
│   ├── RNA-Seq_BH-PreFastQC.sh
│   ├── RNA-Seq_Serum-PostFastQC.sh
│   ├── RNA-Seq_Serum-PreFastQC.sh
│   ├── RNA-Serum-Trim.sh
│   └── Serum-BWA.sh
├── results/
│   ├── Genome-Assembly-IlluminaNanopore/
│   │   ├── Illumina-PreFastQC/
│   │   ├── Illumina-Trimming/
│   │   ├── Illumina-PostFastQC/
│   │   ├── IlluminaNanopore-Assembly/
│   │   ├── IlluminaNanopore-Assembly-QUAST/
│   │   ├── IlluminaNanopore-Assembly-Without-Trimming/
│   │   ├── IlluminaNanopore-Assembly-Without-Trimming-QUAST/
│   ├── Genome-Assembly-PacBio/
│   │   ├── Canu-Assembly/
│   │   ├── QUAST-After-Assembly/
│   │   ├── Prokka-Annotation/
│   │   └── Synteny-Comparison/
│   │   ├── Plasmid_Blast_Results/
│   └── RNA/
│       ├── PreFastQC-RNA-seq_BH/
│       ├── PreFastQC-RNA-seq_Serum/
│       ├── BH-Trimmed/
│       └── Serum-Trimmed/
│       ├── PostFastQC-RNA-seq_BH/
│       ├── PostFastQC-RNA-seq_Serum/
│       ├── BH-Mapped-BWA/
│       ├── Serum-Mapped-BWA/


proj/
  └── uppmax2025-3-3/
      └── nobackup/
            └── work/
                └── doga/
                    │   ├── ERR1797969.err
                    │   ├── ERR1797970.err
                    │   ├── ERR1797971.err
                    │   ├── ERR1797972.err
                    │   ├── ERR1797973.err
                    │   └── ERR1797974.err
                    │   ├── ERR1797969_counts_yes.txt
                    │   ├── ERR1797970_counts_yes.txt
                    │   ├── ERR1797971_counts_yes.txt
                    │   ├── ERR1797972_counts_yes.txt
                    │   ├── ERR1797973_counts_yes.txt
                    │   └── ERR1797974_counts_yes.txt
                    │   ├── htseq_count_BH.err
                    │   ├── htseq_count_BH.out
                    │   ├── htseq_count_serum.err
                    │   └── htseq_count_serum.out
                    │   ├── deseq2.err
                    │   ├── deseq2.out
                    │   └── deseq2_results.csv
                    │   ├── MA_plot.pdf
                    │   └── volcano_plot.pdf
                    │   ├── pacbio_assembly.gff
                    │   ├── pacbio_assembly.gtf
                    │   └── pacbio_assembly_no_fasta.gff
```

Metadata for the paper is retrieved from the source : [SraRunTable.csv](https://github.com/user-attachments/files/19780886/SraRunTable.csv). Preview of the metadata can be seen below.

|Run       |Assay Type|AvgSpotLen|Bases       |BioProject |BioSample   |Center Name |Collection Date|Instrument          |LibLayout|Organism           |Platform |Sample Name      |SRA Study|Strain|Submitter_Id    |
|----------|----------|----------|------------|-----------|------------|------------|---------------|--------------------|---------|------------------|---------|-----------------|---------|------|----------------|
|ERR1797969|RNA-Seq   |200       |5187473600  |PRJEB19025 |SAMEA50749168|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_Serum_1  |ERP021008|E745  |RNA-Seq_Serum_1 |
|ERR1797970|RNA-Seq   |200       |5326876000  |PRJEB19025 |SAMEA50749918|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_Serum_2  |ERP021008|E745  |RNA-Seq_Serum_2 |
|ERR1797971|RNA-Seq   |200       |5521923000  |PRJEB19025 |SAMEA50750668|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_Serum_3  |ERP021008|E745  |RNA-Seq_Serum_3 |
|ERR1797972|RNA-Seq   |200       |5415776800  |PRJEB19025 |SAMEA50751418|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_BHI_1    |ERP021008|E745  |RNA-Seq_BHI_1   |
|ERR1797973|RNA-Seq   |200       |4790668000  |PRJEB19025 |SAMEA50752168|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_BHI_2    |ERP021008|E745  |RNA-Seq_BHI_2   |
|ERR1797974|RNA-Seq   |200       |4648035400  |PRJEB19025 |SAMEA50752918|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |PAIRED   |Enterococcus faecium|ILLUMINA|RNA-Seq_BHI_3    |ERP021008|E745  |RNA-Seq_BHI_3   |
|ERR1800787|Tn-Seq    |51        |357402237   |PRJEB19025 |SAMEA52152418|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |SINGLE   |Enterococcus faecium|ILLUMINA|Tn-Seq_BHI-1     |ERP021008|E745  |Tn-Seq_BHI-1    |
|ERR1800788|Tn-Seq    |51        |339829575   |PRJEB19025 |SAMEA52153168|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |SINGLE   |Enterococcus faecium|ILLUMINA|Tn-Seq_BHI-2     |ERP021008|E745  |Tn-Seq_BHI-2    |
|ERR1800789|Tn-Seq    |51        |338547588   |PRJEB19025 |SAMEA52153918|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |SINGLE   |Enterococcus faecium|ILLUMINA|Tn-Seq_BHI-3     |ERP021008|E745  |Tn-Seq_BHI-3    |
|ERR1800790|Tn-Seq    |51        |907348038   |PRJEB19025 |SAMEA52154668|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |SINGLE   |Enterococcus faecium|ILLUMINA|Tn-Seq_BHI-4     |ERP021008|E745  |Tn-Seq_BHI-4    |
|ERR1800791|Tn-Seq    |51        |508878765   |PRJEB19025 |SAMEA52155418|UMC UTRECHT |2000-01-01     |Illumina HiSeq 2500 |SINGLE   |Enterococcus faecium|ILLUMINA|Tn-Seq_BHI-5     |ERP021008|E745  |Tn-Seq_BHI-5    |
