All BH samples ERR1797974, ERR1797973 and ERR1797972 commonly showed the same warnings/flags:


![Screenshot 2025-05-14 at 23 05 29](https://github.com/user-attachments/assets/828f1f30-4a52-4c93-8d1f-1ac5e82d08ba)

**Per tile sequence quality:** There is a small quality drop between the 61st-66th base, while in general it looks ideal. 


![Screenshot 2025-05-14 at 23 05 55](https://github.com/user-attachments/assets/df6cadc3-6d20-4a7f-8491-cecd2e5df723)

**Per base sequence content:** This always gives a FAIL for RNA-seq data. This is because the first 10-12 bases result from the ‘random’ hexamer priming that occurs during RNA-seq library preparation. This priming is not as random as we might hope giving an enrichment in particular bases for these initial nucleotides.


![Screenshot 2025-05-14 at 23 06 37](https://github.com/user-attachments/assets/a682cf97-4d9a-435a-8eb6-967f52329469)

**Sequence length distribution:** The peak is sharply at 100 bp lane, whereas an ideal peak should rise slowly before 100 bp and peak at 100 bp and drop gradually after. 


![Screenshot 2025-05-14 at 23 06 55](https://github.com/user-attachments/assets/c1c0be09-746f-41f6-9efc-36c840e7acdc)

**Sequence duplication levels:** This should have indicated 0 duplication all along. But there are some zigzag shape towards the end. Normally this indicates a bad quality. However, these reads are RNA reads. So highly expressed genes will naturally produce many identical or nearly identical reads. This leads to high duplication not due to PCR bias, but because those transcripts are genuinely abundant.


![Screenshot 2025-05-14 at 23 07 17](https://github.com/user-attachments/assets/c8750d48-af8b-4d1c-b012-38c87012f53f)

**Overrepresented sequences:** With the same reason above, this gives a warning.


However, it should be noted that these features are not as deadly as per base sequence quality or GC and adapter content. Therefore these should be taken into account as flags/warnings. If the quality don't change too much after trimming, these original reads can perfectly be used in downstream analysis. 