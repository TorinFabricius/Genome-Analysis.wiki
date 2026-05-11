## Read counting

Read counting was performed using featureCounts, where RNA-seq reads were assigned to genes based on the BRAKER3 annotation. Reads overlapping annotated exons were summarized at the gene level.

This resulted in a count matrix containing expression values for approximately 1400 genes across six samples (three control and three heat-treated). The counts varied between samples, suggesting differences in gene expression between the two conditions.

These gene-level counts provide the input for downstream differential expression analysis, enabling statistical comparison of expression levels between control and heat-treated samples.