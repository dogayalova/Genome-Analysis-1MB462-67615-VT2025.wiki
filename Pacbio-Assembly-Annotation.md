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

The results were nearly identical. Only difference was that I found 3 more contigs and consequently higher number of CDS. 

![Visualization of Prokka Annotation of PacBio Assembly on Artemis](https://github.com/user-attachments/assets/3e1b707e-438f-4634-afb5-8a7a54f96821)
Figure 1.Artemis visualization of the annotation.


## INTERPRETATION