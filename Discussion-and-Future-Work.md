## ASSEMBLY

- The Canu pipeline goes as follows : 

```
Load reads into the read database, gkpStore.
Compute k-mer counts in preparation for the overlap computation.
Compute overlaps.
Load overlaps into the overlap database, ovlStore.
Do something interesting with the reads and overlaps.
The read correction task will replace the original noisy read sequences with consensus sequences computed from overlapping reads.
The read trimming task will use overlapping reads to decide what regions of each read are high-quality sequence, and what regions should be trimmed. After trimming, the single largest high-quality chunk of sequence is retained.
The unitig construction task finds sets of overlaps that are consistent, and uses those to place reads into a multialignment layout. The layout is then used to generate a consensus sequence for the unitig.
````

* In the paper, the Celera Assembler was used for the assembly of PacBio reads. Celera and Canu share a common origin that Canu is actually a successor of the Celera Assembler, optimized for handling long-read sequencing technologies like PacBio and Oxford Nanopore. While both pipelines follow a similar structure of overlap-layout-consensus (OLC), Canu introduces improved error correction, adaptive trimming, and more sophisticated repeat handling specifically tailored for noisy long reads. Unlike Canu, Celera may require more manual parameter tuning and is less automated in terms of read correction and trimming. Canu, on the other hand, integrates these steps into a workflow, providing corrected, trimmed, and assembled reads with minimal user intervention. Therefore, although both assemblers are capable of producing high-quality assemblies, Canu’s improvements allow for more robust handling of long-read data with better error tolerance, making it a natural evolution from Celera for modern datasets. These differences between the assemblers could explain why my assembly resulted in a different number of contigs, as Canu handles correction and trimming differently than Celera.

- While running the Canu assembly, k-mer size could be specified to experiment.

- Canu can be used to use PacBio reads polished with Nanopore reads. While Canu does not directly support simultaneous assembly of raw PacBio and Nanopore reads due to differing error profiles, users can first correct each dataset separately and then combine corrected reads for hybrid assembly. Alternatively, hybrid assemblers like Flye or Unicycler could be used.

- Notably, only one contig (tig00000006) is flagged with suggestBubble=yes. Bubbles in the assembly graph often indicate uncertainties such as polymorphisms or sequencing errors. Having only one such flag suggests a relatively clean assembly, however, this issue could be further analyzed as future work.

- One potential improvement would have been to specify the genome as circular during the Canu run. Although this does not affect most downstream analyses, it caused inconsistencies when visualizing circular genomes in tools like MUMmer, particularly during whole-genome alignment with reference sequences.


## RNA MAPPING AND DIFFERENTIAL EXPRESSION
- The RNA reads were mapped to the assembled genome for differential expression analysis. I would argue that since our reads are paired-end, aligning them to the transcriptome rather than the genome could improve mapping accuracy and precision, especially for reads that span exon junctions or contain sequencing artifacts. The second end of paired reads is often harder to align directly to the genome, and transcriptome mapping could help in resolving these alignments more effectively.

![Screenshot 2025-05-17 at 15 59 28](https://github.com/user-attachments/assets/0b2f4387-9bc3-45db-bec9-1e4205d9ba71)    
_[Source of the image](https://uppsala.instructure.com/courses/102097/files/8488025/download?download_frd=1)_

- I used BWA-MEM for mapping, which is a general-purpose aligner optimized for longer reads and genomic DNA. The original paper used Rockhopper, which is designed specifically for bacterial RNA-seq and can better handle operons, small RNAs, and UTRs. This difference in tools may partly explain the discrepancy in the number of differentially expressed genes identified: I found 683 genes (q < 0.001, fold change >2 or <0.5, excluding hypothetical proteins), whereas the paper reported 860 genes. Using Rockhopper might increase sensitivity for bacterial gene expression nuances and could be explored in future analyses to improve gene expression detection accuracy.

