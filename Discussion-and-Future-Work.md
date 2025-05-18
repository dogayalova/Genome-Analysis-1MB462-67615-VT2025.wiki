## ASSEMBLY

- While running the Canu assembly, k-mer size could be specified. 

- Canu can be used to use PacBio reads polished with Nanopore reads. While Canu does not directly support simultaneous assembly of raw PacBio and Nanopore reads due to differing error profiles, users can first correct each dataset separately and then combine corrected reads for hybrid assembly. Alternatively, hybrid assemblers like Flye or Unicycler can be used for streamlined integration.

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

In the paper, the Celera assembler was used :

## RNA MAPPING AND DIFFERENTIAL EXPRESSION
- The RNA reads were mapped to the assembled genome for differential expression analysis. I would argue that since our reads are paired-ended, aligning them to the transcriptome instead of the genome could give a more accurate/higher precision result. Because the second end of paired ends are harder to align to the genome.   

![Screenshot 2025-05-17 at 15 59 28](https://github.com/user-attachments/assets/0b2f4387-9bc3-45db-bec9-1e4205d9ba71)    
_[Source of the image](https://uppsala.instructure.com/courses/102097/files/8488025/download?download_frd=1)_

- There are in total 683 genes I found that exhibited significantly (q < 0.001, fold change in expression of >2 or <0.5 and hypothetical proteins not included) different expression between BH and heat-inactivated serum conditions. However, in the paper they found 860 genes under that condition.
