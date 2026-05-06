RNA-seq reads were obtained from the transcriptomic dataset, and a subset consisting of one control sample and one heat-treated sample was selected.

Each sample consisted of paired-end reads (R1 and R2 files). Quality control was performed using FastQC, which showed overall high read quality, and no additional trimming was required.

RNA-seq reads from three control and three heat-treated samples were mapped separately to the masked genome assembly using HISAT2. Each paired-end sample generated one sorted and indexed BAM file. The overall alignment rates ranged from 4.77% to 6.18%, which is low but expected because the reference assembly represents only a reduced chromosome 3 subset rather than the full genome.