## METHODS

In the analysis, I specified genus and species in the command. 

```python
prokka --outdir ${OUTPUT_DIR}/prokka --prefix pacbio_assembly --genus Enterococcus --species faecium ${GENOME_FILE} 
```

## RESULTS

Prokka performs both structural and functional annotation of prokaryotic genomes and produces corresponding output files. Structural annotation results, such as feature locations and sequences, are provided in files like .gff (GFF3), .fna (nucleotide sequences), .ffn (gene sequences), and .sqn (Sequin file). Functional annotations, indicating the predicted roles of genes and proteins, are given in .faa (protein sequences), .tbl (functional table), and .txt (summary report). Some files, like .gbk (GenBank) and .gff, combine both structural information and functional annotations.


The summary of the results:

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

Result in the paper for Enterococcus faecium strain E745, complete genome assembly annotation ([GenBank: CP014529– CP014535](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_001750885.1/)) is: 

```
contigs: 7
bases: 3.2 Mb
CP014529.1
CDS: 3076
rRNA: 18
tRNA: 71
tmRNA: 1

```
The resulting .gff file preview is as follows:
```
##gff-version 3
##sequence-region tig00000001 1 2762476
##sequence-region tig00000002 1 199383
##sequence-region tig00000003 1 22773
##sequence-region tig00000004 1 14735
##sequence-region tig00000005 1 40014
##sequence-region tig00000006 1 15014
##sequence-region tig00000007 1 16045
##sequence-region tig00000008 1 15429
##sequence-region tig00000009 1 24949
##sequence-region tig00000012 1 4226
tig00000001     Prodigal:002006 CDS     540     1145    .       -       0       ID=EJCDLKNP_00001;inference=ab initio prediction:Prodi
gal:002006,similar to AA sequence:ISfinder:ISEf1;locus_tag=EJCDLKNP_00001;product=IS256 family transposase ISEf1
tig00000001     Aragorn:001002  tRNA    2125    2198    .       +       .       ID=EJCDLKNP_00002;inference=COORDINATES:profile:Aragor
n:001002;locus_tag=EJCDLKNP_00002;product=tRNA-Met(cat)
tig00000001     Prodigal:002006 CDS     2675    3853    .       +       0       ID=EJCDLKNP_00003;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:ISfinder:ISEf1;locus_tag=EJCDLKNP_00003;product=IS256 family transposase ISEf1
tig00000001     Prodigal:002006 CDS     4057    4359    .       -       0       ID=EJCDLKNP_00004;inference=ab initio prediction:Prodigal:002006;locus_tag=EJCDLKNP_00004;product=hypothetical protein
tig00000001     Aragorn:001002  tmRNA   4582    4945    .       -       .       ID=EJCDLKNP_00005;Name=ssrA;gene=ssrA;inference=COORDINATES:profile:Aragorn:001002;locus_tag=EJCDLKNP_00005;product=transfer-messenger RNA%2C SsrA
tig00000001     Prodigal:002006 CDS     5116    5889    .       -       0       ID=EJCDLKNP_00006;eC_number=3.1.3.-;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:Q5XD45;locus_tag=EJCDLKNP_00006;product=Putative phosphatase
tig00000001     Prodigal:002006 CDS     6032    6382    .       +       0       ID=EJCDLKNP_00007;inference=ab initio prediction:Prodigal:002006;locus_tag=EJCDLKNP_00007;product=hypothetical protein
tig00000001     Prodigal:002006 CDS     6363    6485    .       +       0       ID=EJCDLKNP_00008;inference=ab initio prediction:Prodigal:002006;locus_tag=EJCDLKNP_00008;product=hypothetical protein
tig00000001     Prodigal:002006 CDS     6506    7078    .       +       0       ID=EJCDLKNP_00009;Name=srrA_1;db_xref=COG:COG0745;gene=srrA_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:Q9L524;locus_tag=EJCDLKNP_00009;product=Transcriptional regulatory protein SrrA
```

![Visualization of Prokka Annotation of PacBio Assembly on Artemis](https://github.com/user-attachments/assets/3e1b707e-438f-4634-afb5-8a7a54f96821)
_Figure 1_. Artemis visualization of the annotation.


## DISCUSSION

I annotated my PacBio assembly of Enterococcus faecium using Prokka. The resulting genome consisted of 10 contigs spanning ~3.1 Mb, with 3093 coding sequences (CDS), 18 rRNA genes, 70 tRNA genes, and 1 tmRNA. This is highly comparable to the reference annotation of E. faecium strain E745 (GenBank: CP014529–CP014535), which has 7 contigs, 3.2 Mb total length, and 3076 CDS, along with identical rRNA and tmRNA counts and just one additional tRNA. The small difference in contig number likely accounts for the slight increase in CDS in my dataset, which corresponds to the fragmented plasmid contigs. Overall, the structural and functional genome content appears consistent with the published reference.

