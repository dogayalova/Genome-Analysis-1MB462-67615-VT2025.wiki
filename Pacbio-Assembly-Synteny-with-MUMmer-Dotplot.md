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

Figure 1. Synteny Comparison with MUMmer dotplot, E.faecium vs  E.faecalis.

![Synteny Comparison with MUMmer dotplot, E faecium vs  Ref Genome](https://github.com/user-attachments/assets/544e387b-ec00-4596-9c00-5929c896136d)

Fİgure 2. Synteny Comparison with MUMmer dotplot, E.faecium vs  E.faecium reference.

## DISCUSSION

The MUMmer dotplot comparison between different but closely related species did not provide a clear overview of synteny. However, when comparing my assembly to the reference genome, synteny conservation becomes apparent. Short regions at both the beginning and end of the sequence align well and maintain the same order and orientation in both genomes. In contrast, some regions in the middle of the sequence show evidence of inversion. Despite this, the overall order of the region is conserved, but just flipped in direction.

