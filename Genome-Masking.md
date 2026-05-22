## Genome Masking

RepeatModeler was used to generate a custom repeat library for the genome assembly. This library was then used by RepeatMasker to identify and soft-mask repetitive elements in the polished genome.

RepeatMasker masked 1688077 bp out of 9643012 bp, corresponding to 17.51% of the assembly. The resulting masked genome (`pilon_polished.fasta.masked`) was used for downstream structural annotation with BRAKER3.