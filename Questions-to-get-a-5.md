To get a 5:  

Reads quality control
1. How is the quality of your data?
2. How important is read preprocessing for downstream analyses and why?
3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

Reads preprocessing 

4. How many reads have been discarded after trimming?
5. How can this affect your future analyses and results?
6. How is the quality of your data after trimming?
7. What quality threshold did you choose for the leading/trailing/sliding window parameters, and why?  

Genome and Metagenome Assembly
 
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?

Annotation
 
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?

Binning evaluation 
 
12. What is the difference between the estimates of “contamination” and “heterogeneity”?
13. Is it useful to have a rough ID of your assembled genome? Why?  

Homology search  

14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?  

Mapping  

15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?

Expression analyses  

17. What effect and implications does the p-value selection have on the expression results?
18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
19. What would you do to increase the statistical power of your expression analysis?
