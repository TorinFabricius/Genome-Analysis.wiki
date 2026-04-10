# Project Plan: RNA-seq Analysis of Heat Stress Response in Niphotrichum japonicum

## Aim and Research Question
The aim of this project is to investigate how Niphotrichum japonicum responds to heat stress at the gene expression level.
The main research question is:
Which genes are differentially expressed under heat stress and what biological processes are involved in stress tolerance?

## Data and Metadata
The project will use RNA-seq data obtained from public databases (NCBI SRA), as described in the original study.
The dataset includes:
•	Control samples 
•	Heat-treated samples (42°C at multiple time points) 
Metadata will include:
•	Sample ID (SRA accession) 
•	Condition (control vs heat stress) 
•	Time point (1h, 3h, 6h, 12h) 
•	Replicates 
Metadata will be stored in a structured .csv or .tsv file, with one sample per row, following best practices described in the manual.

## Overall Workflow
The project will follow a standard RNA-seq pipeline:
*  Step 1. Quality control 
*  Step 2. Read preprocessing 
*  Step 3. Alignment to reference genome 
*  Step 4. Read counting 
*  Step 5. Differential expression analysis 
*  Step 6. Functional analysis 

## Software and Tools
The following tools will be used:
* FastQC – quality control 
* Trimmomatic / fastp – preprocessing 
* HISAT2 or STAR – read alignment 
* featureCounts / StringTie – read counting 
* DESeq2 (R) – differential expression 
* R – visualization and analysis 

All analyses will be run on UPPMAX, using modules and batch jobs when necessary.

## Description of Each Step
* Step 1 Quality Control: Raw FASTQ files will be checked using FastQC to evaluate read quality.
* Step 2 Preprocessing: Reads will be trimmed to remove adapters and low-quality bases.
* Step 3 Alignment: Reads will be mapped to the reference genome of N. japonicum.
* Step 4 Read Counting: The number of reads mapped to each gene will be quantified.
* Step 5 Differential Expression Analysis: Gene expression between control and heat-treated samples will be compared using DESeq2.
* Step 6 Functional Analysis: Gene Ontology (GO) analysis will be used to interpret biological functions of differentially expressed genes.

## Project Organisation
The project directory will be structured according to recommended practices:
project/
├── data/
│   ├── raw_data/
│   ├── trimmed_data/
│   └── metadata/
├── analyses/
│   ├── 01_preprocessing/
│   ├── 02_alignment/
│   ├── 03_counting/
│   └── 04_expression/
├── code/
└── results/
Large files will be stored on UPPMAX, while scripts and documentation will be tracked via GitHub.

## Time Plan and Checkpoints

## Project Workflow with Timeline and Running Time

| Date | Step | Analysis | Software | Estimated Runtime | Notes |
|------|------|----------|----------|------------------|-------|
| 10/4 | 1 | Project Planning | - | - | Define workflow and data |
| 15/4 | 2 | Genome Assembly | Flye / Canu | ~18–48 h | Longest step, run as batch job |
| 16/4 | 3 | Assembly (continued) | Flye / Canu | Continued | Monitor job |
| 21/4 | 4 | Genome Polishing | Pilon / DeepVariant | ~13–24 h | Requires mapped reads |
| 24/4 | 5 | Genome Masking | RepeatMasker / RepeatModeler | ~8 h | Identify repeats |
| 28/4 | 6 | Annotation | BRAKER3 | ~24h mapping + ~8h annotation | Very time-consuming |
| 05/5 | 7 | Functional Annotation | eggNOG-mapper | ~18 h | Functional classification |
| 08/5 | 8 | RNA Preprocessing | Trimmomatic | ~1 h per file | Depends on number of samples |
| 11/5 | 9 | RNA Mapping | HISAT2 / STAR | ~20–30 min | Fast step |
| 13/5 | 10 | Read Counting | featureCounts | ~12 h | Important step |
| 19/5 | 11 | Differential Expression | DESeq2 | Few minutes | Done in R |
| 19/5 | 12 | GO Analysis | rrvgo | Few minutes | Interpretation step |
| 22/5 | 13 | Documentation | GitHub Wiki | - | Finalize project |

The project will follow these checkpoints:
•	Before lab session 1: Project plan completed 
•	Early stage: Quality control and preprocessing 
•	Mid stage: Alignment and read counting 
•	Final stage: Differential expression and interpretation 
Time-consuming steps (e.g. alignment) will be run as batch jobs on UPPMAX.

## Expected Results
It is expected that:
•	Heat stress will cause upregulation of stress-related genes (e.g. HSPs) 
•	Genes related to growth and photosynthesis will be downregulated 
•	Functional analysis will highlight stress response pathways

## Potential Challenges
•	Learning command-line tools 
•	Managing large datasets 
•	Interpreting bioinformatics outputs 
These will be addressed using:
•	Software documentation 
•	Course materials 
•	Support from teachers and peers

## Reproducibility and Documentation
The project will be documented using GitHub, including:
•	All scripts and commands 
•	Description of each analysis step 
•	Results and interpretations 
This ensures reproducibility and follows course requirements. 





