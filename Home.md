Welcome to the Genome-Analysis wiki!

Project Plan: RNA-seq Analysis of Heat Stress Response in Niphotrichum japonicum

1. Aim and Research Question
The aim of this project is to investigate how Niphotrichum japonicum responds to heat stress at the gene expression level.
The main research question is:
Which genes are differentially expressed under heat stress and what biological processes are involved in stress tolerance?

2. Data and Metadata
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

3. Overall Workflow
The project will follow a standard RNA-seq pipeline:
 Step 1. Quality control 
 Step 2. Read preprocessing 
 Step 3. Alignment to reference genome 
 Step 4. Read counting 
 Step 5. Differential expression analysis 
 Step 6. Functional analysis 
This workflow follows the recommended structure of connecting input/output data across steps.

4. Software and Tools
The following tools will be used:
•	FastQC – quality control 
•	Trimmomatic / fastp – preprocessing 
•	HISAT2 or STAR – read alignment 
•	featureCounts / StringTie – read counting 
•	DESeq2 (R) – differential expression 
•	R – visualization and analysis 
All analyses will be run on UPPMAX, using modules and batch jobs when necessary.

5. Description of Each Step
Step 1: Quality Control
Raw FASTQ files will be checked using FastQC to evaluate read quality.
Step 2: Preprocessing
Reads will be trimmed to remove adapters and low-quality bases.
Step 3: Alignment
Reads will be mapped to the reference genome of N. japonicum.
Step 4: Read Counting
The number of reads mapped to each gene will be quantified.
Step 5: Differential Expression Analysis
Gene expression between control and heat-treated samples will be compared using DESeq2.
Step 6: Functional Analysis
Gene Ontology (GO) analysis will be used to interpret biological functions of differentially expressed genes.

6. Project Organisation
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

7. Time Plan and Checkpoints
The project will follow these checkpoints:
•	Before lab session 1: Project plan completed 
•	Early stage: Quality control and preprocessing 
•	Mid stage: Alignment and read counting 
•	Final stage: Differential expression and interpretation 
Time-consuming steps (e.g. alignment) will be run as batch jobs on UPPMAX.

8. Expected Results
It is expected that:
•	Heat stress will cause upregulation of stress-related genes (e.g. HSPs) 
•	Genes related to growth and photosynthesis will be downregulated 
•	Functional analysis will highlight stress response pathways

9. Potential Challenges
•	Learning command-line tools 
•	Managing large datasets 
•	Interpreting bioinformatics outputs 
These will be addressed using:
•	Software documentation 
•	Course materials 
•	Support from teachers and peers

10. Reproducibility and Documentation
The project will be documented using GitHub, including:
•	All scripts and commands 
•	Description of each analysis step 
•	Results and interpretations 
This ensures reproducibility and follows course requirements. 


