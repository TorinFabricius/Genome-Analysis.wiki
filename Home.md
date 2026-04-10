# Project Plan: RNA-seq Analysis of Heat Stress Response in *Niphotrichum japonicum*

## 1. Aim and Research Question

The aim of this project is to investigate how *Niphotrichum japonicum* responds to heat stress at the gene expression level.

The main research question is:  
**Which genes are differentially expressed under heat stress, and which biological processes are associated with this response?**

---

## 2. Data and Metadata

The project will use RNA-seq data obtained from public databases (NCBI SRA), as described in the original study.

The dataset includes:
- Control samples  
- Heat-treated samples (42°C at multiple time points)

Metadata will include:
- Sample ID (SRA accession)  
- Condition (control vs heat stress)  
- Time point (1h, 3h, 6h, 12h)  
- Replicates  

Metadata will be stored in a structured `.csv` or `.tsv` file, with one sample per row, following best practices.

---

## 3. Input and Output Data

### Input:
- Raw RNA-seq reads (FASTQ files)  
- Reference genome and annotation files  
- Metadata describing experimental conditions  

### Output:
- Quality control reports  
- Trimmed reads  
- Alignment files (BAM)  
- Count matrix  
- List of differentially expressed genes  
- Functional enrichment results  

---

## 4. Overall Workflow

The project will follow a standard RNA-seq analysis pipeline:

1. Quality control  
2. Read preprocessing  
3. Alignment to reference genome  
4. Read counting  
5. Differential expression analysis  
6. Functional analysis  

---

## 5. Software and Tools

The following tools will be used:

- **FastQC** – quality control  
- **Trimmomatic / fastp** – preprocessing  
- **HISAT2 or STAR** – read alignment  
- **featureCounts / StringTie** – read counting  
- **DESeq2 (R)** – differential expression  
- **R** – visualization and analysis  

All analyses will be run on **UPPMAX**, using modules and batch jobs when necessary.

---

## 6. Description of Each Step

- **Step 1: Quality Control**  
  Raw FASTQ files will be checked using FastQC to assess read quality.

- **Step 2: Preprocessing**  
  Reads will be trimmed to remove adapters and low-quality bases.

- **Step 3: Alignment**  
  Reads will be mapped to the reference genome of *Niphotrichum japonicum*.

- **Step 4: Read Counting**  
  The number of reads mapped to each gene will be quantified.

- **Step 5: Differential Expression Analysis**  
  Gene expression between control and heat-treated samples will be compared using DESeq2.

- **Step 6: Functional Analysis**  
  Gene Ontology (GO) analysis will be used to interpret biological functions of differentially expressed genes.

---

## 7. Project Organisation

The project directory will be structured as follows:
