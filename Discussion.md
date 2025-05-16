## ASSEMBLY

The Canu pipeline goes as follows : 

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

