# 🧬 Mycobacterium-tuberculosis-Variant-Calling-Pipeline 🧬 
Mycobacterium tuberculosis variant calling, SNP and INDEL identification, SnpEff functional annotation, and gene-level mutation analysis using Python 

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Bioinformatics](https://img.shields.io/badge/Bioinformatics-Genomics-green)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)
![BCFtools](https://img.shields.io/badge/Variant%20Calling-BCFtools-purple)
![SnpEff](https://img.shields.io/badge/Annotation-SnpEff-red)
![NGS](https://img.shields.io/badge/NGS-Whole%20Genome%20Sequencing-blue)

## 📌 Overview

An end-to-end bioinformatics pipeline for identifying, filtering, annotating, and characterizing genomic variants in *Mycobacterium tuberculosis* using next-generation sequencing (NGS) data.

The pipeline utilizes publicly available sequencing data from the NCBI BioProject **PRJNA522942** and the *Mycobacterium tuberculosis* H37Rv reference genome.

This workflow integrates established bioinformatics tools with Python-based downstream analysis to investigate single nucleotide polymorphisms (SNPs), insertions and deletions (INDELs), functional consequences, and high-impact genetic mutations.

The pipeline is implemented in a Jupyter Notebook and designed for execution in Google Colab.

## 🎯 Objectives

- Retrieve publicly available paired-end sequencing data.
- Perform sequencing read quality assessment and preprocessing.
- Align sequencing reads against the H37Rv reference genome.
- Identify SNPs and INDELs using BCFtools.
- Filter variants based on sequencing depth and quality.
- Annotate genomic variants using a custom SnpEff database.
- Identify high-impact mutations and affected genes.
- Investigate gene-associated biological functions using Gene Ontology.
- Generate statistical summaries, visualizations, and downloadable results.

## 🧬 Dataset Information

| Parameter | Description |
|---|---|
| Organism | Mycobacterium tuberculosis |
| BioProject | PRJNA522942 |
| Data source | NCBI SRA / European Nucleotide Archive |
| Reference genome | H37Rv |
| Reference assembly | GCF_000195955.2 |
| Sequencing layout | Paired-end |
| Input format | FASTQ |
| Annotation format | GFF3 |
| Variant format | VCF |
| Ploidy | Haploid (1) |

**Dataset:** [NCBI BioProject PRJNA522942](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA522942)

**Reference genome:** [NCBI H37Rv Reference Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000195955.2/)

## ⚙️ Tools and Technologies

| Tool | Application |
|---|---|
| Python | Pipeline automation and data analysis |
| FastQC | Raw and processed read quality assessment |
| MultiQC | Aggregated quality control reporting |
| fastp | Adapter trimming and read filtering |
| BWA-MEM | Reference genome alignment |
| SAMtools | BAM processing, duplicate marking and coverage analysis |
| BCFtools | Variant calling, filtering and extraction |
| SnpEff | Functional variant annotation |
| BGzip | VCF compression |
| Tabix | VCF indexing |
| UniProt REST API | Gene Ontology annotation retrieval |
| Pandas | Data manipulation |
| Matplotlib | Statistical visualization |
| Seaborn | Gene-level visualization |
| Google Colab | Cloud-based computational environment |

## 🔬 Pipeline Workflow

<img width="2172" height="724" alt="Mycobacterium Tuberculosis Variant Calling Pipeline" src="https://github.com/user-attachments/assets/e949a580-77b9-4f21-bebe-f5677de6585f" />






```mermaid
flowchart TD
    A[NCBI BioProject PRJNA522942] --> B[ENA Metadata Retrieval]
    B --> C[Paired-end FASTQ Download]
    C --> D[FastQC and MultiQC]
    D --> E[Read Trimming using fastp]
    E --> F[Post-trimming Quality Control]
    F --> G[BWA-MEM Alignment]
    R[H37Rv Reference Genome] --> G
    G --> H[SAMtools Sorting and Indexing]
    H --> I[Alignment and Coverage Statistics]
    I --> J[Duplicate Marking]
    J --> K[BCFtools Variant Calling]
    K --> L[Variant Quality Filtering]
    L --> M[SNP and INDEL Classification]
    L --> N[SnpEff Functional Annotation]
    R --> O[Custom SnpEff Database]
    O --> N
    N --> P[High-impact Mutation Analysis]
    N --> Q[Functional Effect Analysis]
    P --> S[Gene-level Mutation Profiling]
    S --> T[UniProt GO Annotation]
    M --> U[Variant Statistics]
    T --> V[Final Reports and Visualizations]
    Q --> V
    U --> V
    V --> W[Results ZIP Archive]
```

## 🚀 Installation and Execution

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the `Mycobacterium tuberculosis Variant Calling Pipeline.ipynb` notebook.
3. Connect to a runtime.
4. Select **Runtime → Run all**.
5. Download the generated results archive.

The notebook automatically installs the primary bioinformatics tools and downloads the required reference genome and sequencing data.

### Option 2: Linux Environment

Install the required bioinformatics dependencies:

```bash
sudo apt-get update

sudo apt-get install -y \
    bwa samtools bcftools fastqc multiqc fastp \
    openjdk-17-jre-headless wget curl pigz tabix unzip
```

Install the required Python libraries:

```bash
pip install pandas requests matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook Mycobacterium tuberculosis Variant Calling Pipeline.ipynb
```

For local execution, adapt the Google Colab-specific `/content/` paths used during SnpEff installation.

## 🧪 Pipeline Methodology

### Step 1: Reference Genome Preparation

Download the H37Rv reference genome and corresponding GFF3 annotation from NCBI.

Generate reference genome indexes using:

```bash
bwa index data/reference/H37Rv.fasta

samtools faidx data/reference/H37Rv.fasta
```

### Step 2: Sequencing Data Retrieval

Retrieve sequencing metadata from the European Nucleotide Archive API using BioProject accession `PRJNA522942`.

The notebook automatically:

- Retrieves available sequencing runs.
- Identifies paired-end sequencing samples.
- Selects the first available paired-end run.
- Downloads forward and reverse FASTQ files.
- Exports sequencing metadata to CSV.

### Step 3: Quality Control

FastQC evaluates raw sequencing reads, while MultiQC generates an aggregated initial quality control report.

Quality assessment includes:

- Per-base sequencing quality
- GC content
- Sequence length distribution
- Adapter contamination
- Sequence duplication levels

### Step 4: Read Trimming and Filtering

fastp is used for adapter detection and read preprocessing.

| Parameter | Threshold |
|---|---|
| Qualified base quality | Phred 20 |
| Minimum read length | 50 bp |
| Paired-end adapter detection | Enabled |
| Threads | 2 |

Post-trimming quality assessment is performed using FastQC.

### Step 5: Reference Genome Alignment

High-quality sequencing reads are aligned against the H37Rv reference genome using BWA-MEM.

SAMtools is subsequently used for:

- SAM-to-BAM conversion
- Coordinate sorting
- BAM indexing
- Alignment statistics
- Genome coverage assessment
- Mate information correction
- Duplicate marking

### Step 6: Variant Calling

Genomic variants are identified using BCFtools mpileup and call.

```bash
bcftools mpileup \
    -f data/reference/H37Rv.fasta \
    -q 20 -Q 20 \
    -a FORMAT/DP,FORMAT/AD \
    -Ou sample.deduplicated.bam | \
bcftools call --ploidy 1 -mv -Oz \
    -o raw_variants.vcf.gz
```

| Parameter | Value |
|---|---|
| Minimum mapping quality | 20 |
| Minimum base quality | 20 |
| Ploidy | 1 |
| Variant caller | Multiallelic caller |
| Output | Compressed VCF |

### Step 7: Variant Filtering

Variants are retained using the following filtering criteria:

| Filter | Threshold |
|---|---|
| Variant quality (QUAL) | ≥ 30 |
| Sequencing depth (DP) | ≥ 10 |

```bash
bcftools filter \
    -i 'QUAL>=30 && FORMAT/DP>=10' \
    -Oz \
    -o filtered_variants.vcf.gz \
    raw_variants.vcf.gz
```

Filtered variants are subsequently classified into SNPs and INDELs.

### Step 8: Functional Variant Annotation

A custom SnpEff database is constructed using the H37Rv reference genome and GFF3 annotation.

SnpEff predicts potential functional consequences of genomic variants.

| Impact | Example consequences |
|---|---|
| HIGH | Frameshift, stop gained, start lost |
| MODERATE | Missense variants |
| LOW | Synonymous variants |
| MODIFIER | Intergenic and other noncoding variants |

Annotated variants are exported to a structured CSV file containing chromosome, genomic position, reference allele, alternate allele, quality, genotype, depth, and functional annotation.

### Step 9: High-Impact Mutation Analysis

Variants containing a SnpEff HIGH-impact annotation are extracted for downstream analysis.

The workflow includes:

- Identification of potentially disruptive mutations.
- Extraction of associated gene names.
- Gene-wise mutation frequency analysis.
- Identification of the top 10 affected genes.
- Horizontal bar chart visualization.

### Step 10: Gene Ontology Analysis

The UniProt REST API is used to retrieve Gene Ontology annotations for the top 10 genes.

Functional annotations are categorized into:

- **Biological Process (BP)**
- **Molecular Function (MF)**
- **Cellular Component (CC)**

Gene Ontology terms are summarized according to their occurrence across the selected genes.

### Step 11: Variant Statistics and Visualization

The pipeline generates:

- SNP counts
- INDEL counts
- Combined SNP and INDEL counts
- Functional effect distribution
- High-impact mutation distribution
- Top 10 affected genes
- Gene Ontology term summaries

## 📂 Project Directory Structure

```text
MTB-Variant-Calling-Pipeline/
│
├── Mycobacterium tuberculosis Variant Calling Pipeline.ipynb
├── README.md
│
├── data/
│   ├── raw/
│   ├── reference/
│   │   ├── H37Rv.fasta
│   │   └── H37Rv.gff
│   └── trimmed/
│
├── results/
│   ├── qc/
│   │   ├── fastp_report.html
│   │   └── fastp_report.json
│   │
│   ├── aligned/
│   │   ├── *.sorted.bam
│   │   └── *.deduplicated.bam
│   │
│   ├── variants/
│   │   ├── raw_variants.vcf.gz
│   │   ├── filtered_variants.vcf.gz
│   │   ├── SNPs.vcf.gz
│   │   └── INDELs.vcf.gz
│   │
│   ├── annotations/
│   │   ├── annotated_variants.vcf.gz
│   │   ├── annotated_variants.csv
│   │   ├── high_impact_variants.csv
│   │   ├── high_impact_gene_summary.csv
│   │   └── effect_summary.csv
│   │
│   └── reports/
│       ├── SRA_metadata.csv
│       ├── multiqc_report.html
│       ├── alignment_statistics.txt
│       ├── coverage_statistics.txt
│       ├── snpeff_build.log
│       ├── variant_counts.csv
│       ├── go_enrichment_results.csv
│       ├── go_term_summary.csv
│       └── variant_effect_distribution.png
│
└── MTB_Variant_Calling_Results.zip
```

## 📊 Expected Results

| Output | Description |
|---|---|
| MultiQC report | Initial sequencing quality summary |
| fastp report | Read preprocessing statistics |
| Alignment statistics | Read mapping performance |
| Coverage statistics | Reference genome coverage |
| Filtered VCF | Quality-filtered genomic variants |
| SNP and INDEL VCFs | Variant classification |
| Annotated variants CSV | Functional variant annotations |
| High-impact variants CSV | Potentially disruptive mutations |
| Gene summary CSV | Gene-wise mutation distribution |
| GO term summary | Functional annotation summary, when available |
| Variant effect plot | Functional consequence distribution |
| Results ZIP | Consolidated analysis outputs |

## 🔍 Scientific Applications

- Bacterial comparative genomics
- Tuberculosis genomic research
- Microbial genome characterization
- Genetic variation analysis
- Functional mutation profiling
- Pathogen genomic surveillance research
- Exploratory antimicrobial resistance research
- Bioinformatics education and training

## ⚠️ Limitations

- The current implementation processes one paired-end sequencing run by default.
- Duplicate reads are marked rather than physically removed.
- Gene-level mutation counts use the first SnpEff annotation entry, which may not always correspond to the HIGH-impact consequence.
- Gene Ontology analysis provides functional annotation summaries rather than statistically tested enrichment.
- Software versions are not fully pinned.
- Predicted functional consequences require further biological validation.
- This pipeline is intended for research and educational purposes, not clinical diagnosis or drug susceptibility prediction.

## 🔮 Future Enhancements

- Multi-sample batch processing
- Automated workflow management using Nextflow or Snakemake
- Reproducible Conda and Docker environments
- Improved transcript and gene-level annotation parsing
- Statistical Gene Ontology enrichment analysis
- Interactive genomic visualization dashboards
- Automated comparative genomic reports

## 📚 References and Resources

- [NCBI Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra)
- [European Nucleotide Archive](https://www.ebi.ac.uk/ena/browser/home)
- [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
- [MultiQC](https://multiqc.info/)
- [fastp](https://github.com/OpenGene/fastp)
- [BWA](https://github.com/lh3/bwa)
- [SAMtools](https://www.htslib.org/)
- [BCFtools](https://samtools.github.io/bcftools/)
- [SnpEff](https://pcingola.github.io/SnpEff/)
- [UniProt](https://www.uniprot.org/)
- [Gene Ontology Consortium](https://geneontology.org/)

## 👩‍🔬 Author

**Dr. Nilofer Shaikh**

Researcher | Bioinformatics | Computational Biology | Genomics | Multi-Omics Data Analysis

**Future Omics — Bioinformatics Made Easy**

- [Google Scholar](https://scholar.google.com/citations?user=iH5LZyUAAAAJ&hl=en)
- [YouTube Channel](https://www.youtube.com/@Bioinformatics_Made_Easy)
- [Subscribe to Future Omics](https://www.youtube.com/@Bioinformatics_Made_Easy?sub_confirmation=1)

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome. Feel free to open an issue or submit a pull request.

## 📜 License

A repository license has not yet been specified.

## ⭐ Support

If you find this repository useful, consider giving it a star and sharing it with the bioinformatics research community.

**Follow Future Omics — Bioinformatics Made Easy for more bioinformatics pipelines, computational biology tutorials, and genomics workflows.**

---

**Keywords:** Mycobacterium tuberculosis, Variant Calling, Bioinformatics, NGS, Whole Genome Sequencing, SNP, INDEL, BWA, SAMtools, BCFtools, SnpEff, Gene Ontology, Python, Google Colab, Computational Genomics.
