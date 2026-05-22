## Quality Control (FastQC)

FastQC was performed on both long-read (Nanopore) and short-read (Illumina) sequencing data to assess data quality before further analysis.

The Illumina short reads showed generally high quality across all bases, with low levels of adapter contamination. This indicates that the data is suitable for downstream analysis, although trimming will still be performed as a standard preprocessing step.

In contrast, the Nanopore long reads showed lower quality scores. This is expected, as Nanopore sequencing typically has a higher raw error rate compared to Illumina sequencing. Despite the lower quality, these reads will still be used for genome assembly, as long reads are essential for reconstructing the genome structure.

Overall, the results confirm that:
- Illumina reads are suitable for polishing and RNA-seq analysis  
- Nanopore reads are suitable for genome assembly despite lower quality  

The next step in the pipeline is trimming of the Illumina reads using Trimmomatic.

## Trimming and Quality Control

After trimming the Illumina reads using Trimmomatic, FastQC was performed again.

The results showed improved overall quality and reduced adapter content, confirming that trimming was successful. The paired reads were used for downstream analysis.

## FastQC before and after trimming on R1 illumina
<img width="600" height="400" alt="R1_fastqc_before_trimming" src="https://github.com/user-attachments/assets/5defcf3c-4ac0-4449-953a-94c230e0bc43" />
<img width="600" height="400" alt="R1_fastqc_after_trimming" src="https://github.com/user-attachments/assets/92ee15b5-d6e7-4bf4-8662-fded5a048367" />