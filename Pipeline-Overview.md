# Pipeline Overview

The Methylhead workflow processes raw WGBS or panel-based FASTQ files to deliver QC-checked methylation matrices and risk scores. Each step is containerized for reproducibility.

## Workflow Steps

1. **Raw Data Input**
   - Paired-end/single-end FASTQ
2. **Trim Galore**: Adapter and quality trimming
3. **BWA-meth Alignment**: Bisulfite-aware mapping
4. **Sambamba Sort**: Sorting BAMs
5. **Duplicate Marking**
6. **MethylDackel**: Per-CpG methylation extraction
7. **BedGraph Generation**
8. **QC Metrics** (Samtools, Picard)
9. **MethylKit Analysis**: Aggregation, EWAS
10. **Cell Count Estimation**
11. **Composite DNAm Scores**
12. **MultiQC & Quarto Report**
13. **Association Testing**

For a detailed breakdown, see below or the [README](../blob/main/README.md).
