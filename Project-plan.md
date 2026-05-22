# Project Plan: Genome Assembly and RNA-seq Analysis of Heat Stress Response in *Niphotrichum japonicum*

## 1. Introduction

*Niphotrichum japonicum* is a stress-tolerant moss capable of surviving extreme environmental conditions such as heat and drought. Studying its genome and gene expression can provide insights into the genetic mechanisms underlying stress tolerance. This knowledge may be useful for understanding plant adaptation and could have applications in agriculture, for example in developing more resilient crops.

---

## 2. Aim and Research Question

The aim of this project is to construct and analyse the genome of *Niphotrichum japonicum* and to investigate gene expression changes under heat stress conditions.

The main research question is:  
**Which genes are differentially expressed under heat stress, and which biological processes are associated with this response?**

---

## 3. Data and Metadata

The project will use sequencing data obtained from public databases (NCBI SRA), as described in the original study (Zhou et al., 2023).

For computational feasibility, this project will focus on **chromosome 3 (chr3)** of the Niphotrichum japonicum genome rather than the full genome.

### Data types:
- Long-read sequencing data (Nanopore) from chromosome 3 for genome assembly  
- Short-read sequencing data (Illumina) from chromosome 3 for polishing  
- RNA-seq data (Illumina) for gene expression analysis  

### Metadata will include:
- Sample ID (SRA accession)  
- Condition (control vs heat stress)  
- Time point (1h, 3h, 6h, 12h)  
- Replicates  

Metadata will be stored in a structured `.csv` or `.tsv` file, with one sample per row and one variable per column, following best practices (no spaces, consistent naming).

---

## 4. Input and Output Data

### Input:
- Raw sequencing reads (FASTQ files)  
- Reference genome (assembled during project)  
- Annotation files  
- Metadata  

### Output:
- Assembled genome (FASTA)  
- Polished genome  
- Quality reports (QUAST, BUSCO)  
- Gene annotations  
- Functional annotation results  
- RNA-seq alignment files (BAM)  
- Count matrix  
- List of differentially expressed genes  
- Functional enrichment results  

---

## 5. Overall Workflow

The project consists of two main parts:

### Genome analysis:
1. Reads preprocessing (quality control + trimming)  
2. Genome assembly  
3. Genome polishing  
4. Assembly evaluation  
5. Genome masking  
6. Structural annotation  
7. Functional annotation  

### RNA-seq analysis:
8. Quality control  
9. Read preprocessing  
10. RNA mapping  
11. Read counting  
12. Differential expression analysis  
13. Functional analysis  

The RNA-seq analysis depends on the genome assembly and annotation, as the assembled genome is used as a reference for read mapping.

---

## 6. Software and Tools

### Genome analysis:
- **FastQC** – quality control  
- **Trimmomatic** – preprocessing  
- **Flye** – genome assembly  
- **Pilon / DeepVariant** – polishing  
- **QUAST** – assembly evaluation  
- **BUSCO** – completeness assessment  
- **RepeatMasker / RepeatModeler** – genome masking  
- **BRAKER3** – structural annotation  
- **eggNOG-mapper** – functional annotation  

### RNA-seq analysis:
- **FastQC** – quality control  
- **Trimmomatic** – preprocessing  
- **HISAT2 / STAR** – alignment  
- **featureCounts** – read counting  
- **DESeq2 (R)** – differential expression  
- **rrvgo (R)** – functional enrichment  

All analyses will be performed on **UPPMAX**, using modules and batch jobs for computationally intensive steps.

---

## 7. Description of Each Step

### Genome analysis:

- **Quality control and preprocessing:**  
  Raw reads will be checked using FastQC and trimmed to remove low-quality bases and adapters to ensure high-quality input data.

- **Genome assembly:**  
  Long reads will be assembled using Flye to reconstruct the genome sequence.

- **Polishing:**  
  The assembly will be improved using Illumina reads with Pilon or DeepVariant to correct sequencing errors.

- **Assembly evaluation:**  
  Genome quality will be assessed using QUAST and BUSCO to evaluate completeness and accuracy.

- **Genome masking:**  
  Repetitive elements will be identified using RepeatMasker/RepeatModeler to improve annotation accuracy.

- **Annotation:**  
  Gene prediction will be performed using BRAKER3 to identify gene structures.

- **Functional annotation:**  
  Gene functions will be assigned using eggNOG-mapper to connect genes to biological roles.

---

### RNA-seq analysis:

- **Quality control:**  
  RNA-seq reads will be checked using FastQC.

- **Preprocessing:**  
  Reads will be trimmed using Trimmomatic.

- **Mapping:**  
  Reads will be aligned to the assembled genome using HISAT2 or STAR.

- **Read counting:**  
  Gene expression levels will be quantified using featureCounts.

- **Differential expression:**  
  DESeq2 will be used to identify genes that are differentially expressed between conditions.

- **Functional analysis:**  
  GO enrichment analysis will be performed using rrvgo to interpret biological functions.

---

## 8. Project Organisation

The project directory will be structured as follows:

```
project/
├── data/
│   ├── raw_data/
│   ├── trimmed_data/
│   └── metadata/
├── analyses/
│   ├── 01_preprocessing/
│   ├── 01_preprocessing_trimmed/
│   ├── 02_assembly/
│   ├── 02_assembly_2/
│   ├── 02_busco/
│   ├── 02_quast/
│   ├── 03_polishing/
│   ├── 03_busco/
│   ├── 03_quast/
│   ├── 04_masking/
│   ├── 05_annotation/
│   ├── 06_rna_analysis/
│   └── 07_functional_annotation/
├── code/
└── results/
```

Raw data will not be copied but accessed using symbolic links to avoid unnecessary storage usage on UPPMAX.

---

## 9. Data Management

The project will be run on UPPMAX, where storage is limited. Symbolic links (`ln -s`) will be used to access raw data instead of copying files. Large files will be stored in compressed format when possible.

Scripts and documentation will be tracked using GitHub, while large datasets will remain on UPPMAX.

---

## 10. Time Plan and Checkpoints

### Project Workflow with Timeline and Running Time

| Date | Step | Analysis | Software | Estimated Runtime | Notes |
|------|------|----------|----------|------------------|-------|
| 10/4 | 1 | Project Planning | - | - | Define workflow |
| 15/4 | 2 | Genome Assembly | Flye | ~18–48 h | Main bottleneck |
| 21/4 | 3 | Genome Polishing | Pilon / DeepVariant | ~13–24 h | Improve assembly |
| 24/4 | 4 | Genome Masking | RepeatMasker | ~8 h | Identify repeats |
| 28/4 | 5 | Annotation | BRAKER3 | ~32 h | Very time-consuming |
| 05/5 | 6 | Functional Annotation | eggNOG-mapper | ~18 h | Assign gene functions |
| 08/5 | 7 | RNA QC + Trimming | FastQC + Trimmomatic | ~1 h/file | Preprocess RNA data |
| 11/5 | 8 | RNA Mapping | HISAT2 / STAR | ~20–30 min | Fast step |
| 13/5 | 9 | Read Counting | featureCounts | ~12 h | Important step |
| 19/5 | 10 | Differential Expression | DESeq2 | Few minutes | Identify DE genes |
| 19/5 | 11 | Functional Analysis | rrvgo | Few minutes | Interpretation |
| 22/5 | 12 | Documentation | GitHub Wiki | - | Finalize project |

### Checkpoints:
- Early stage: genome assembly and preprocessing  
- Mid stage: annotation and RNA mapping  
- Final stage: differential expression and interpretation  

The most time-consuming steps (assembly, polishing, annotation) will be run as batch jobs on UPPMAX.

---

## 11. Expected Results

It is expected that:
- A high-quality genome assembly will be obtained  
- Genes related to stress response (e.g. heat shock proteins) will be upregulated  
- Genes involved in photosynthesis and growth will be downregulated  
- Functional analysis will highlight stress-related biological pathways  

---

## 12. Potential Challenges

Potential challenges include:
- Long runtime for genome assembly and annotation  
- Handling large datasets on UPPMAX  
- Interpreting differential expression results  

The workflow may be adjusted if unexpected issues arise.

---

## 13. Reproducibility and Documentation

The project will be documented using GitHub, including:
- All scripts and commands  
- Description of each analysis step  
- Results and interpretations  

The GitHub repository will include both code and a wiki documenting the workflow and progress.