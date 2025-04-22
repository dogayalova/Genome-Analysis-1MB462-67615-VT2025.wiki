- The trimming parameters for BH reads were as follows: 
```python
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50
```

- The results of the quality check were not too different than the pre-FastQC results. That is because, as seen from the Sequence Length Distribution plot on the result .html, the sequence length starts from the 100 bp line. Thus, changing the parameter MINLEN:50 would not produce a different result.

<img width="592" alt="Screenshot 2025-04-22 at 16 26 07" src="https://github.com/user-attachments/assets/c5c892ca-4094-4313-86c7-595409614967" />


- About other results; 

- Per tile sequence quality means: ....
- Per base sequence content means.... 
- Sequence length distribution means...
- Sequence Duplication level indicate....
- Overrepresented sequences can result in ....