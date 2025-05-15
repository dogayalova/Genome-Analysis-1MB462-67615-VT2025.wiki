## TRIMMED AND UNTRIMMED READS ON PROJ FOLDER

- There are both trimmed and untrimmed reads on Uppmax for Serum samples. I checked the quality of both. Then, I trimmed the trimmed one again and checked the quality again. 
-  Compared to untrimmed ones in the project folder, trimmed reads are better in quality. A quick snapshot of them is here:

![Screenshot 2025-05-15 at 10 37 50](https://github.com/user-attachments/assets/7a122100-9666-4c7c-a2c5-3f12b7586f4b)
![Screenshot 2025-05-15 at 10 38 33](https://github.com/user-attachments/assets/a264b199-e30d-4c54-a099-547e1e12f531) 



As can be seen, per base sequence content, per sequence GC content, and adapter content improved. Since GC and adapter contents are important and decides which ones we can continue the analysis with, trimmed ones are definitely better.

After this comparison, we will continue with analysing the pre-fastqc of trimmed reads in more detail.

NOTE: The sam pre-fastqc file was used the check quality of both untrimmed (ex:ERR1797969_pass_1_fastqc.html) and trimmed ones (ex:trim_paired_ERR1797971_pass_2.fastq.gz). The code in the github is set for untrimmed ones as it was the latest but could be changed to trimmed ones with the path change.

## PRE-QUALITY CHECK WITH FASTQC
All folders are accessible here:



![Screenshot 2025-05-15 at 11 09 22](https://github.com/user-attachments/assets/cab234ab-b59b-4df2-a85b-8f64bdc69d31)
![Screenshot 2025-05-15 at 11 09 55](https://github.com/user-attachments/assets/3655c532-6599-4bcb-9601-61b27023ae7c)
Basic statistics and per base sequence quality looks good and not problematic.   

![Screenshot 2025-05-15 at 11 14 10](https://github.com/user-attachments/assets/98cb7945-bc6b-46b5-82a9-006f624bccca)  
Average quality per read (Phred score) is very high (38) which is good and makes it good for downstream analysis.   

![Screenshot 2025-05-15 at 11 29 56](https://github.com/user-attachments/assets/61e39ea9-c553-48b9-bf4c-fb98f4f1d0ff) 
Per base N content value is good that is 0 because....  

![Screenshot 2025-05-15 at 11 33 17](https://github.com/user-attachments/assets/cb5c51a3-cc6c-4d05-ade4-737825d21bbf)  
Adapter content is 0 which is what we aretrying the achieve anyways.

The errors were pretty much the same with BH samples.
![Screenshot 2025-05-15 at 10 54 54](https://github.com/user-attachments/assets/c520eae8-4f32-4243-b429-0f2bb0eb87d2)  
**Per tile sequence quality:**
A minor drop in quality is observed between base positions 60-61. 

![Screenshot 2025-05-15 at 10 56 33](https://github.com/user-attachments/assets/25ef7c51-638f-4ae2-93d2-effaeed425a7)  

**Per base sequence content:**
This error is more prominent in all second pair of paired reads. This consistently fails for RNA-seq datasets as mentioned for BH samples also, so it was expected.

![Screenshot 2025-05-15 at 10 57 42](https://github.com/user-attachments/assets/1eb8ec0c-87e6-41e0-ba7d-a6688e58eadf)
![Screenshot 2025-05-15 at 10 58 05](https://github.com/user-attachments/assets/b99ac87a-33b5-4246-91e0-68f2f70126e2)  

**Per sequence GC content**
It deviates a lot from the theoretical distribution, especially consistently the second paired of the paired reads. It can cause problems in the downstream analysis. 

![Screenshot 2025-05-15 at 11 02 45](https://github.com/user-attachments/assets/3aa52fd9-021c-40e6-a0d1-a86499948059)  

**Sequence length distribution**
It is not optimal as the case for BH.  


![Screenshot 2025-05-15 at 11 03 30](https://github.com/user-attachments/assets/21af5070-54f8-43a4-a874-f21d824a8247)  
**Sequence duplication levels**
Again, as the case for BH samples, we see some zigzags which could be the indicator of repetitive overexpressed genes which is natural for RNA reads.


![Screenshot 2025-05-15 at 11 04 43](https://github.com/user-attachments/assets/2477a451-d716-4606-9ce8-5ba6f0aac49b)  
**Overrepresented sequences**
This warning is also a typical outcome for RNA-seq data, for the same reason that abundant transcripts dominate the library.

It’s important to note that these flags are not critical errors like poor per base sequence quality, extreme GC bias, or adapter contamination. They should be interpreted as expected characteristics of RNA-seq data rather than red flags. If the quality doesn’t significantly improve after trimming, the original reads are still suitable for downstream analyses.


## TRIMMING WITH TRIMMOMATIC

* The trimming parameters for BH reads were as follows:
```python


```

## POST-QUALITY CHECK WITH FASTQC

The quality check results after trimming were nearly identical to the pre-trimming FastQC results. This outcome is expected, as the Sequence Length Distribution plot in the FastQC report shows that all reads already start at 100 bp. This indicates that the raw reads were likely clean, adapter-free, and of full length to begin with, meaning the trimming step didn’t have much to remove. As a result, adjusting the MINLEN:50 parameter had no effect—since no reads were shorter than that threshold in the first place.


Downstream analysis will be continued with the untrimmed,original reads (trim_paired_ERR1797970) found on /proj/uppmax2025-3-3. 