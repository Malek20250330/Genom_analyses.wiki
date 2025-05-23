#  Systems biology of industrial oxytetracycline production in *Streptomyces rimosus*:
# the secrets of a mutagenized hyperproducer

## Project Plan

### Summary

The purpose of the study in this article is to investigate the molecular changes in *Streptomyces rimosus* after mutagenesis that result in increased oxytetracycline production. The goal is to identify key genetic and metabolic alterations that lead to enhanced antibiotic production and to explore the potential for improving the production of other polyketides through genetic modifications. The result of the study showed that the mutagenesis of *S.rimosus* gives rise to genomic instability, leading to genetic rearrangements that contributed to increased oxytetracycline production. The upregulation of the oxytetracycline biosynthesis gene cluster and alterations in metabolic pathways related to CoA-precursors were key drivers of the increased antibiotic production. Overall, the results emphasize how genomic enginiering can be used to optimize bacterial strains for enhanced antibiotic production and potentially other natural product biosynthesis.

### Objective

The aim of this project is to Reproduce the genome of *Streptomyces rimosus* and Re-analyze the data from the study on *Streptomyces rimosus* genome and transcriptome analysis, focusing on comparing the mutant strain HP126 to the wild-type strain R7 in terms of gene expression and the effects on oxytetracylcline production. To investigate how Genomic rearrangements in the mutant strain *S.rimosus* HP126 affect its gene expressions and What are the differences in gene expression between the mutant strain HP16 and the wild-type strain, and how do these differences relate to the production of oxytetracycline.

## Types of data and space needed for storage

Genomic data: Raw sequencing reads (short and long reads) for assembly, and resulting genome files (FASTA format). Can be several GB in size.
RNA-seq data: Processed sequence alignment files and differential expression results. Can take up to 10-20 GB.


## Types of Analyses and Software 

### Types of analyses

* Reads Quality control 
* Long Reads preprocessing 
* Short Reads preprocessing: trimming and quality check (before and after)
* Genom assembly of Nanopore reads
* Assembly polishing with illumina reads
* Assembly quality assessment
* Genom annotation
* Mapping and counting RNA-seq reads, and analysing differential expression
* Synteny comparision with the wild-type genome

### Types of software

* FastQC
* Porechop
* Trimmomatic
* Flye for long reads DNA assembly
* Pilon for short reads DNA assembly
* MUMmerplot, Quast
* Prokka
* BWA
* FeatureCounts
* DESeq2
* BLAST
* ACT

| Analysis                   | Type                                   | Software    | Running time                     | Checkpoints |
|----------------------------|----------------------------------------|------------|----------------------------------|-------------|
| Reads Quality Control      | DNA, RNA                              | FastQC     | 1 min (2 cores), 15 min (2 cores) | 04/4        |
| Long reads preprocessing   | DNA                                   | Porechop   | 1.5 h (2 reads)                  | Optional    |
| Short reads preprocessing  | DNA, RNA                              | Trimmomatic | < 5 min/sample (2 cores), < 15 min/sample (2 cores) | 06/4        |
| Assembly                   | DNA, Nanopore (long reads), DNA, illumina (short reads) | Flye, Pilon | 2 h (2 cores), < 5 min (2 cores) | 10/4        |
| Assembly evaluation        | DNA                                   | Mummerplot | < 5 min (1 core)                 | 22/4        |
| Annotation                 | DNA                                   | Prokka     | < 10 min (2 cores)               | 25/4        |
| Aligner                    | DNA indexing, DNA paired-end reads, RNA paired-end reads | BWA | < 1 min (2 cores), < 10 min (2 cores), < 15 min/sample (2 cores) | 14/5        |
| Differential Expression    | RNA                                   | featureCounts, DESeq2      | A few minutes, 30 min/sample (2 cores) | 20/5        |
| Genome comparison         | DNA                                   | Blast      | < 1 min (2 cores)                | 23/5        |
| Visualization              | DNA                              | Act        | N/A                              | 23/5        |


## Data Organization

### Folder Structure

* Genome_analyses/fastqc_raw (for quality before processing, DNA and RNA)
* Genome _analyses/trimmed_data (for processing of DNA and RNA)
* Genome_analyses/fastqc_trim (for quality control after trimming, DNA and RNA)
* Genom_analyses/Processed_data/genomic (for assembled genomes and evaluation)
* Genome_analyses/Processed_data/RNA_seq (for aligned reads, DESeq2 results)
* Genome_analyses/Annotation (for DNA)
* Genome_analyses/Result/Differential_expression (for RNA)
* Genome_analyses/Result/compare (for Blast)
* Genome_analyses/Result/Figures (for visualization)
* Genome_analyses/Code/ (several file)



## Data Management

Use version control (GitHub) to track changes to scripts or analysis workflows. Keep README file for each folder explaining the contents and the version of the data.






