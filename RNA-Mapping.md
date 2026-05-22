RNA-seq reads were obtained from the transcriptomic dataset. An initial test analysis was performed using one control sample and one heat-treated sample to verify the RNA-seq workflow.

After successful testing, all six available samples (three control and three heat-treated) were included in the final analysis. Each sample consisted of paired-end reads (R1 and R2 files).

Quality control was performed using FastQC, which showed overall high read quality and no major issues requiring additional trimming.

The RNA-seq reads were mapped separately to the masked genome assembly using HISAT2, generating one sorted and indexed BAM file per sample. The overall alignment rates ranged from 4.77% to 6.18%, which is low but expected because the reference assembly represents only a reduced chromosome 3 subset rather than the full genome.