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
```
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
```

Large data files will be stored on UPPMAX, while scripts and documentation will be tracked using GitHub.

---

## 8. Time Plan and Checkpoints

### Project Workflow with Timeline and Running Time

| Date | Step | Analysis | Software | Estimated Runtime | Notes |
|------|------|----------|----------|------------------|-------|
| 10/4 | 1 | Project Planning | - | - | Define workflow and data |
| 08/5 | 2 | Quality Control | FastQC | ~10 min | Check read quality |
| 08/5 | 3 | RNA Preprocessing | Trimmomatic | ~1 h per file | Clean reads |
| 11/5 | 4 | RNA Mapping | HISAT2 / STAR | ~20–30 min | Map reads to genome |
| 13/5 | 5 | Read Counting | featureCounts | ~12 h | Generate count matrix |
| 19/5 | 6 | Differential Expression | DESeq2 | Few minutes | Identify DE genes |
| 19/5 | 7 | Functional Analysis | R (GO analysis) | Few minutes | Interpretation |
| 22/5 | 8 | Documentation | GitHub Wiki | - | Finalize project |

### Checkpoints
- Before first lab session: Project plan completed  
- Early stage: Quality control and preprocessing  
- Mid stage: Alignment and read counting  
- Final stage: Differential expression and interpretation  

Time-consuming steps (e.g. read counting) will be run as batch jobs on UPPMAX.

---

## 9. Expected Results

It is expected that:
- Heat stress will lead to upregulation of stress-related genes (e.g. heat shock proteins)  
- Genes involved in photosynthesis and growth will be downregulated  
- Functional analysis will reveal enrichment of stress-response pathways  

---

## 10. Potential Challenges

Potential challenges include:
- Handling large RNA-seq datasets on UPPMAX  
- Correctly interpreting differential expression results  
- Understanding software parameters and outputs  

These will be addressed using software documentation, course materials, and support from teachers and peers.

---

## 11. Reproducibility and Documentation

The project will be documented using GitHub, including:
- All scripts and commands  
- Descriptions of each analysis step  
- Results and interpretations  

This ensures reproducibility and follows course requirements.