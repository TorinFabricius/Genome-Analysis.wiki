RNA-seq reads were obtained from the transcriptomic dataset and a subset of samples (one control and one heat-treated) was selected for analysis.

Quality control was performed using FastQC. The reads showed overall high quality, and no additional trimming was required.

The selected RNA-seq reads were aligned to the masked genome assembly using HISAT2. The resulting alignments were converted to BAM format, sorted, and indexed using SAMtools.

The overall alignment rate was 5.74%, which is relatively low but expected, as the reference genome represents only a subset (chromosome 3) rather than the complete genome.