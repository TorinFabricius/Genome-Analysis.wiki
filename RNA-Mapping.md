RNA-seq reads were obtained from the transcriptomic dataset, and a subset consisting of one control sample and one heat-treated sample was selected.

Each sample consisted of paired-end reads (R1 and R2 files). Quality control was performed using FastQC, which showed overall high read quality, and no additional trimming was required.

The reads were aligned to the masked genome assembly using HISAT2. The resulting alignments were converted to BAM format, sorted, and indexed using SAMtools.

The overall alignment rate was 5.74%, which is relatively low but expected, as the reference genome represents only a subset (chromosome 3) rather than the complete genome.