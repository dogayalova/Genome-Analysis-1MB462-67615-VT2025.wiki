## METHODS

For the plasmid identification, the small contigs that are not the main genome obtained from the Canu assembly were gathered in a file and BLASTed on the NCBI website with Standard Nucleotide BLAST. The organism was specified as E.faecium and under the parameter *Program Selection*, it was chosen to be optimized for Somewhat similar sequences (blastn).


## RESULTS

Table 1. Plasmids found.

| Contig   | Description                                                | Scientific Name   | Common Name | Taxid | Max Score | Total Score | Query Cover | E Value | % Ident | Length  | Accession    |
|----------|------------------------------------------------------------|-------------------|-------------|-------|-----------|-------------|-------------|---------|---------|---------|--------------|
| tig2 | E. faecium strain E745 plasmid pl1, complete sequence      | E.faecium | NA          | 1352  | 295500    | 295500      | 99%         | 0.0     | 99.79   | 223688  | CP014530.1    |
| tig3     | E. faecium strain E745 plasmid pl5, complete sequence      | E.faecium   | NA          | 1352  | 40734     | 40969       | 100%        | 0.0     | 99.72   | 55167   | CP014534.1    |
| tg4      | E. faecium strain E745 plasmid pl1, complete sequence      | E.faecium   | NA          | 1352  | 22829     | 29208       | 100%        | 0.0     | 99.39   | 223688  | CP014530.1    |
| tig5     | E. faecium strain E745 plasmid pl2, complete sequence      | E.faecium   | NA          | 1352  | 48168     | 1000000     | 100%        | 0.0     | 99.98   | 32423   | CP014531.1    |
| tig6     | E. faecium strain E745 plasmid pl5, complete sequence      | E.faecium   | NA          | 1352  | 26852     | 26852       | 100%        | 0.0     | 99.77   | 55167   | CP014534.1    |
| tig7     | E. faecium strain E745 plasmid pl4, complete sequence      | E.faecium   | NA          | 1352  | 27647     | 48055       | 100%        | 0.0     | 98.50   | 17254   | CP014533.1    |
| tig8     | E. faecium strain E745 plasmid pl3, complete sequence      | E.faecium   | NA          | 1352  | 16652     | 27939       | 100%        | 0.0     | 99.75   | 9310    | CP014532.1    |
| tig9     | E. faecium strain E745 plasmid pl6, complete sequence      | E.faecium   | NA          | 1352  | 44784     | 45602       | 100%        | 0.0     | 99.87   | 65558   | CP014535.1    |
| tig12     | E. faecium strain E745 plasmid pl6, complete sequence      | E.faecium   | NA          | 1352  | 7522      | 7522        | 100%        | 0.0     | 99.62   | 65558   | CP014535.1    |


Table 1. Plasmids by the original study.

<img width="663" alt="Screenshot 2025-05-16 at 17 49 43" src="https://github.com/user-attachments/assets/601905b9-c553-4541-8def-3c0e98b164f9" />


## DISCUSSION
The exact plasmids as in the paper are successfully found. However, some contigs were aligned to the same plasmids, such as contig2-contig4 and contig3-contig6. This shows a small fragmentation in the assembly for the plasmids part. This difference explains the contig number difference between my project and the original study. They assembled PacBio reads along with other reads and techniques to polish while I only used PacBio reads alone. However, I could still manage to find the correct plasmids. 


