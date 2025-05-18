## METHODS

Based on the [website](https://darlinglab.org/mauve/user-guide/progressivemauve.html) for user guide : 
- Preview of the script for running the analysis:

```python

# Run progressiveMauve
progressiveMauve --output=mauve.xmfa /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-PacBio/Synteny-  
Comparison/Efaecalis.fna /home/doya3905/Genome-Analysis-1MB462-67615-VT2025/results/Genome-Assembly-PacBio/Prokka-   
Annotation/prokka/pacbio_assembly.fna

```

## RESULTS


![Synteny Comparison with Mauve, E faecium vs  E faecalis](https://github.com/user-attachments/assets/ed381ac9-477c-4e20-ac9b-d72b8ffb942f)

Figure 1. Synteny Comparison with Mauve, E.faecium vs. E.faecalis


## DISCUSSION

Again, as happened for MUMmer plot, not specifying the genome as circular in the Canu assembly step creates some problems in the synteny part. The comparison tools process the genome as linear, and thus to compare and see the synteny is difficult.