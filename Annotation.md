Structural annotation was performed using BRAKER3, which combines RNA-seq evidence with ab initio gene prediction.

The masked genome assembly was used as input together with RNA-seq alignments in BAM format. RNA-seq data provided evidence of expressed regions and exon-intron boundaries, improving gene prediction accuracy.

BRAKER3 integrates GeneMark-ET for training and AUGUSTUS for gene prediction. The analysis was run using a Singularity container.

The resulting annotation file (GTF format) contains predicted gene models, including gene structures and exon-intron organization.

A total of 1417 genes and 1775 transcripts were predicted. The higher number of transcripts reflects alternative splicing, where a single gene can give rise to multiple transcript isoforms.