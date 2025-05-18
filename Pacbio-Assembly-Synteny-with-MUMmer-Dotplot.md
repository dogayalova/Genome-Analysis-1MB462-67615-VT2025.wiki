## METHODS

- Preview of the script for running the analysis:

```python

# Step 1: Align genomes
nucmer --prefix=$OUT_PREFIX $REF_GENOME $QUERY_GENOME

# Step 2: Filter alignments (1-to-1 best matches)
delta-filter -1 ${OUT_PREFIX}.delta > ${OUT_PREFIX}.filtered.delta

# Step 3: Create dot plot
mummerplot --png --layout -p $OUT_PREFIX ${OUT_PREFIX}.filtered.delta
```

## RESULTS

![Synteny Comparison with MUMmer dotplot, E faecium vs  E faecalis](https://github.com/user-attachments/assets/9f5b4d25-0da9-4438-b06a-e639ece741f8)

Figure 1. Synteny Comparison with MUMmer dotplot, E faecium vs  E faecalis.

## DISCUSSION

Since I haven't specified "circular genome" while performing the assembly with Canu, it is treated as a linear genome in MUMmer Dotplot. Thus, it didn't produce any meaningful results. Even when compared with the reference genome ([E.faecium vs. E.faecium MUMmer Dotplot](https://github.com/dogayalova/Genome-Analysis-1MB462-67615-VT2025/wiki/PacBio-Assembly-Quality-Control)), it failed to produce a linear plot. 