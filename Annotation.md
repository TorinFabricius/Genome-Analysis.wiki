## Structural annotation

Structural annotation was performed using BRAKER3, which combines RNA-seq evidence with ab initio gene prediction.

The masked genome assembly was used as input together with RNA-seq alignments in BAM format. RNA-seq data provided evidence of expressed regions and exon-intron boundaries, improving gene prediction accuracy.

BRAKER3 integrates GeneMark-ET for training and AUGUSTUS for gene prediction. The analysis was run using a Singularity container.

The resulting annotation file (GTF format) contains predicted gene models, including gene structures and exon-intron organization.

A total of 1417 genes and 1775 transcripts were predicted. The higher number of transcripts reflects alternative splicing, where a single gene can give rise to multiple transcript isoforms.

## Functional annotation

Functional annotation was performed using eggNOG-mapper based on the protein sequences predicted by BRAKER3.

A total of 1114 predicted proteins received functional annotations, including putative protein functions, Gene Ontology (GO) terms, KEGG pathway information, and conserved protein domains.

The annotations provide biological context for the predicted genes and enable interpretation of the differential expression results. Several annotated genes were associated with stress response, regulation, and protein modification processes, which may be relevant for the heat stress response.

Examples of annotated genes include:

- HSP70 family proteins, which function as molecular chaperones during heat stress.
- CDC48 family proteins involved in protein quality control and stress responses.
- MYB transcription factors involved in transcriptional regulation.

These annotations support the hypothesis that heat treatment activates cellular stress response pathways.